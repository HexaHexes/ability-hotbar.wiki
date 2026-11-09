# Content bars

> **Audience:** developer

A **content bar** is a registered hotbar whose content belongs to the
registering mod: players cannot assign abilities to it, the ability menu
never lists it, and its cells are whatever the mod's provider says they are
this frame. (Assignable bars are the other kind - see
[Developer guide](Developer-Guide).)

## Registering the bar

The one-call ritual registers the bar as non-assignable on both
distributions, with the load-bearing order: the bar must exist before a
scope declaration or a provider validates it.

```java
public static void registerContentBar(ResourceLocation barId, String displayNameKey) {
...
public static void registerContentBar(ResourceLocation barId, String displayNameKey,
        ResourceLocation styleId) {
...
public static void registerContentBar(ResourceLocation barId, String displayNameKey,
        BarTextures textures) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/content/HotbarContentProviders.java` (abridged - each overload's javadoc and body sit between the signatures)

- Idempotent: an identical second call is a no-op (mod setup may run more
  than once); the same id with a different name key fails loudly with the id.
- `styleId` resolves the style's textures at registration - an unknown style
  throws `IllegalArgumentException` carrying both ids, so register styles
  before the bars that use them (see [Styles](Styles)).
- `textures` is the sprite override form; null becomes `BarTextures.DEFAULT`
  (vanilla). The `ability_hotbar:` namespace is reserved for built-ins.

The lower-level path, when you want the registration record yourself:

```java
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable) {
...
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable,
        BarTextures textures) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarRegistry.java` (abridged - each overload's javadoc and body sit between the signatures)

```java
public static void register(ResourceLocation barId, HotbarContentProvider provider) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/content/HotbarContentProviders.java`

`HotbarContentProviders.register` validates loudly: a null id or provider, an
id that is not a registered hotbar, an **assignable** bar (assignable bars
keep attachment-owned state; providers exist only for content-owned bars),
or a duplicate provider for the same bar all throw.

**No provider-supplier parameter**, by design: a supplier argument links its
target class at the call site on both distributions, so a client-reading
provider would crash a dedicated server with a `BootstrapMethodError` before
the helper ran. Keep the provider half in your own dist-gated `register` call,
whose call site never links on the server. Registration itself is callable on
both distributions; invocation is client-only - only the GUI layer extracts a
frame and only the input handler asks the emptiness question.

## Worked registrations

Two real registrations show the two shapes the seam allows. The first uses
the one-call helper - pseudocore-curios' curios bar, registered at common
setup with the provider half behind the dist gate:

```java
public static void register() {
    if (registered) {
        return;
    }
    registered = true;
    HotbarContentProviders.registerContentBar(CURIO_BAR, BAR_NAME_KEY);
    AbilityBarScopes.register(AbilityCoreBridge.PRESS_ID, CURIO_BAR);
    if (FMLEnvironment.dist == Dist.CLIENT) {
        HotbarContentProviders.register(CURIO_BAR, new CuriosBarContentProvider());
    }
}
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/compat/CuriosBarBridge.java`

The order is load-bearing: the bar exists before the scope declaration and
the provider registration, which both validate it. The `registered` latch
keeps the scope call, which has no idempotence of its own, to a single
pass.

The second is the lower-level form, used by ability-iss for its spellbook
bar - deliberately *not* through the helper, with the reason recorded where
the decision was made:

```java
public static void register() {
    if (registered) {
        return;
    }
    registered = true;
    HotbarRegistry.register(CURIO_BAR, BAR_NAME_KEY, false);
    AbilityBarScopes.register(CAST_ID, CURIO_BAR);
    if (FMLEnvironment.dist == Dist.CLIENT) {
        HotbarContentProviders.register(CURIO_BAR, new SpellbookBarContentProvider());
    }
}
```

Source: ability-iss, `src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java`

The javadoc on that call records the dist-safety story: the helper's
supplier argument (since removed, hotbar#120) was evaluated on both
distributions and linked the client-only provider class on a dedicated
server - a `BootstrapMethodError` at common setup before the helper ran a
line. Both forms above boot on both distributions; the helper form is the
shorter one whenever the plain non-assignable registration is enough.

## Worked providers

The smallest real provider is pseudocore-curios': six positional cells, one
per Curios slot, each rendering the equipped core's own item stack. The
class implements only the two required methods; everything else takes its
default:

```java
public final class CuriosBarContentProvider implements HotbarContentProvider {

    @Override
    public int slotCount() {
        // Six positional cells always: without a player (or without the
        // slot) every cell is simply empty, and ContentPlan requires [1, 18].
        return PseudocoreCurios.SLOT_COUNT;
    }

    @Override
    public ItemStack slotStack(int index) {
        if (index < 0 || index >= PseudocoreCurios.SLOT_COUNT) {
            return ItemStack.EMPTY;
        }
        var player = Minecraft.getInstance().player;
        return player == null ? ItemStack.EMPTY : ActiveCore.slotStack(player, index);
    }
}
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/client/CuriosBarContentProvider.java`

`hasContent()` stays at its derived default - any non-empty cell - which is
also the skip-empty answer. No `activeSlot()` is named, so the bar's stored
selected cell wins the frame without a lookup.

The texture-style provider is ability-iss' spellbook bar: spells have no
item form, so cells draw icons and the stack path stays empty. The
overload-bearing methods:

```java
@Override
public int slotCount() {
    var container = currentContainer();
    if (container == null) {
        // ContentPlan requires [1, 18]; no book is one empty cell
        // behind hasContent() = false, so the bar stays hidden.
        return 1;
    }
    return Math.max(1, Math.min(container.getMaxSpellCount(), SpellbookBarBridge.MAX_CELLS));
}

@Override
public ItemStack slotStack(int index) {
    // Spells are textures, not items - icons carry the cells (iconId);
    // the stack path stays empty so the item renderer never runs.
    return ItemStack.EMPTY;
}

@Override
@Nullable
public ResourceLocation iconId(int index) {
    var container = currentContainer();
    if (container == null || !SpellbookBarBridge.isSpellCell(container, index)) {
        return null;
    }
    return container.getSpellAtIndex(index).getSpell().getSpellIconResource();
}

@Override
@Nullable
public AbilityAvailability availabilityFor(@Nullable Player player, int index) {
    if (player == null) {
        // No player, no reads: the global tuple (book-has-spells) stays
        // the answer rather than a fabricated one.
        return null;
    }
    var container = currentContainer();
    if (container == null || !SpellbookBarBridge.isSpellCell(container, index)) {
        return null;
    }
    SpellData data = container.getSpellAtIndex(index);
    AbstractSpell spell = data.getSpell();
    PlayerCooldowns cooldowns = ClientMagicData.getCooldowns();
    CooldownInstance entry = cooldowns == null
            ? null
            : cooldowns.getSpellCooldowns().get(spell.getSpellId());
    int remaining = entry == null ? 0 : entry.getCooldownRemaining();
    int total = entry == null ? 0 : entry.getSpellCooldown();
    int manaCost = spell.getManaCost(data.getLevel());
    float mana = ClientMagicData.getPlayerMana();
    return SpellCellOverlays.forCell(remaining, total, manaCost, data.isLocked(), mana);
}

@Override
public boolean hasContent() {
    var container = currentContainer();
    return container != null && container.getActiveSpellCount() > 0;
}
```

Source: ability-iss, `src/main/java/org/bitwisemadness/abilityiss/client/SpellbookBarContentProvider.java`

The two providers together cover the interface's range: item-stack cells
with defaults only, and icon cells with per-cell availability opted in.
Between them, the remaining defaults (`emptyCellTexture`, `activeSlot`)
stay unused - a content bar that wants custom empty-cell chrome or its own
framed cell opts in the same way.

## Seeding assignable cells

A content bar can also seed the assignments its cells carry, so the
server-side state matches what the provider draws. pseudocore-curios seeds
its whole bar from the live Curios slots in one pass - a core's slot gets
its press verb, an empty slot is cleared:

```java
public static void seed(ServerPlayer player) {
    if (!isLoaded()) {
        return;
    }
    SeededAssignments.seedAll(player, CURIO_BAR, PseudocoreCurios.SLOT_COUNT, slot -> {
        ItemStack stack = ActiveCore.slotStack(player, slot);
        return ReleaseRecallAction.isCore(stack.getItem())
                ? AbilityCoreBridge.PRESS_ID.toString()
                : null;
    });
}
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/compat/CuriosBarBridge.java`

`seedAll` validates up front so a bad count mutates nothing, then persists
once and echoes one snapshot instead of one per cell. The overwrite is
idempotent and authoritative - Curios is the source of truth - so the mod
re-runs it on login and on every slot change. ability-iss seeds by the same
helper with a per-slot predicate (`isSpellCell`), so a book with a gap
seeds around the gap and seed and display can never disagree.

## The provider interface

```java
public interface HotbarContentProvider {
...
    int slotCount();
...
    ItemStack slotStack(int index);
...
    default boolean hasContent() {
...
    default int activeSlot() {
...
    @Nullable
    default ResourceLocation emptyCellTexture() {
...
    @Nullable
    default ResourceLocation iconId(int index) {
...
    @Nullable
    default AbilityAvailability availabilityFor(@Nullable Player player, int index) {
...
}
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/content/HotbarContentProvider.java` (abridged - each method's javadoc and default body sit between the signatures; the table below carries the contracts)

| Method | Contract |
|---|---|
| `slotCount()` | Cells to draw this frame, re-read every frame, within `[1, ContentPlan.MAX_CELLS]` (18). The renderer draws exactly this many in one row at the built-in cell size. |
| `slotStack(int index)` | The display stack for one cell, `index` in `[0, slotCount())`. Rendered through vanilla item rendering, so tint, foil and other mods' item-render passes fire. `ItemStack.EMPTY` means an empty cell. |
| `hasContent()` | The skip-empty answer the wheel asks before landing on the bar. The default derives it: any non-empty cell means content. |
| `activeSlot()` | The cell framed with the bar's selection frame - the cell the bar's own verb acts on. Default `-1` for none; when it is `-1` the state's selected slot becomes the framed cell. |
| `emptyCellTexture()` | Background sprite for empty cells. `null` (default) means the hotbar's own empty-cell chrome, clipped to this bar's cells so no ghost frames from the nine-slot texture show. |
| `iconId(int index)` | Texture for a cell that renders **no stack** (texture-style cells). `null` (default) means render the stack; a stack always wins over an icon for the same cell. |
| `availabilityFor(Player, int)` | Per-cell availability replacing the ability-global overlay tuple for that cell's cooldown/cost overlays. `null` (default) = not opted in, global tuple unchanged. |

Every call is guarded: a provider that throws, a count outside `[1, 18]`, a
framed cell outside the plan or a rejected index produces an **empty plan** -
the bar draws nothing for that frame, logged once per bar id for the session,
never a crash. A provider that counts as empty is also empty for skip-empty.

## Bar texture recipe

The two sprites a bar draws - background strip and selection frame - are
optional per-bar overrides:

```java
public record BarTextures(@Nullable ResourceLocation background,
        @Nullable ResourceLocation selection)
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/BarTextures.java` (abridged - the javadoc documents the atlas recipe shown below)

Null halves fall back to the vanilla `hud/hotbar` / `hud/hotbar_selection`
(a registration without overrides renders identically to one that predates
the record). The ids must resolve in the GUI sprite atlas (`blitSprite`):

- ship `assets/<namespace>/gui/sprites/<path>.png`
- add a directory source for your namespace in
  `assets/<namespace>/atlases/gui.json`

That is the data-driven registration vanilla's own sprites use. Either pass
the `BarTextures` straight into `register`/`registerContentBar`, or name a
registered style with the `styleId` overload so the set is reusable.

The full atlas shape, for a mod id `mymod` and two sprites:

```
assets/mymod/gui/sprites/hud/ability_bar.png
assets/mymod/gui/sprites/hud/ability_bar_selection.png
assets/mymod/atlases/gui.json
```

```json
{
  "sources": [
    { "type": "directory", "source": "hud", "prefix": "hud/" }
  ]
}
```

A texture shipped but not sourced in the atlas never resolves; the bar
renders the vanilla sprite instead. Null halves of the record fall back the
same way, so a set that overrides only the background still works.

## Related pages

- [Styles](Styles) - registering a named texture set and the player-facing
  cycler.
- [Developer guide](Developer-Guide) - scopes, the query layer and what an
  ability provider should declare.
- [API surface](Api-Surface) - the verbatim signatures behind this page's
  registration calls.
- [Config reference](Config-Reference) - the display settings that govern
  how any bar renders.
