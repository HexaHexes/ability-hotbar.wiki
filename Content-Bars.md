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
public static void registerContentBar(ResourceLocation barId, String displayNameKey)
public static void registerContentBar(ResourceLocation barId, String displayNameKey,
        ResourceLocation styleId)
public static void registerContentBar(ResourceLocation barId, String displayNameKey,
        BarTextures textures)
```

- Idempotent: an identical second call is a no-op (mod setup may run more
  than once); the same id with a different name key fails loudly with the id.
- `styleId` resolves the style's textures at registration - an unknown style
  throws `IllegalArgumentException` carrying both ids, so register styles
  before the bars that use them (see [Styles](Styles)).
- `textures` is the sprite override form; null becomes `BarTextures.DEFAULT`
  (vanilla). The `ability_hotbar:` namespace is reserved for built-ins.

The lower-level path, when you want the registration record yourself:

```java
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable)
public static HotbarRegistration register(ResourceLocation id, String displayNameKey,
        boolean assignable, BarTextures textures)
public static void register(ResourceLocation barId, HotbarContentProvider provider)
```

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

## The provider interface

```java
public interface HotbarContentProvider {
    int slotCount();
    ItemStack slotStack(int index);
    default boolean hasContent()
    default int activeSlot()
    @Nullable
    default ResourceLocation emptyCellTexture()
    @Nullable
    default ResourceLocation iconId(int index)
    @Nullable
    default AbilityAvailability availabilityFor(@Nullable Player player, int index)
}
```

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

Null halves fall back to the vanilla `hud/hotbar` / `hud/hotbar_selection`
(a registration without overrides renders identically to one that predates
the record). The ids must resolve in the GUI sprite atlas (`blitSprite`):

- ship `assets/<namespace>/gui/sprites/<path>.png`
- add a directory source for your namespace in
  `assets/<namespace>/atlases/gui.json`

That is the data-driven registration vanilla's own sprites use. Either pass
the `BarTextures` straight into `register`/`registerContentBar`, or name a
registered style with the `styleId` overload so the set is reusable.

## Related pages

- [Styles](Styles) - registering a named texture set and the player-facing
  cycler.
- [Developer guide](Developer-Guide) - scopes, the query layer and what an
  ability provider should declare.
- [Config reference](Config-Reference) - the display settings that govern
  how any bar renders.
