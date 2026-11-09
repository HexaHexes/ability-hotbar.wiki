# Developer guide

> **Audience:** developer

A bar is one of two kinds, decided at registration:

| | Assignable bar | Content bar |
|---|---|---|
| Who fills the cells | players, through the menu | the owning mod, each frame |
| Listed in the ability menu | yes | never - its content belongs to the owner |
| Owns attachment state | yes (per-player, saved, kept on death) | no; mod-seeded assignments are stored but players can never write them |
| Style choice | player-owned, cycles in the menu | fixed at registration, keeps the mod's brand |

```java
public record HotbarRegistration(ResourceLocation id, String displayNameKey, boolean assignable,
        BarTextures textures) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarRegistration.java`

```java
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable) {
...
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable,
        BarTextures textures) {
...
public static List<HotbarRegistration> all() {
...
public static List<HotbarRegistration> assignableBars() {
...
public static boolean isAssignable(ResourceLocation id) {
...
public static boolean isBuiltin(ResourceLocation id) {
...
public static ResourceLocation builtinBarId(int index) {
...
public static int builtinIndex(ResourceLocation id) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarRegistry.java` (abridged - each method's javadoc and body sit between the signatures)

Rules: the `ability_hotbar:` namespace is reserved for built-ins (registration throws), the display name key must not be blank, and a duplicate id throws `IllegalStateException`. Built-in bars are **not** registered - they have positional ids `ability_hotbar:bar_N` and answer `isAssignable` by pattern; registered bars answer with their flag, and unknown ids are not assignable. The registration list preserves order, which is the cycle set's tail: built-in window first, then registered bars. Content bars are covered in [Content bars](Content-Bars).

Example - the two constants a content-bar mod declares and registers, the
whole identity of the Pseudocore curios bar:

```java
/** The addon's bar id: registered non-assignable, cells = Curios slots. */
public static final ResourceLocation CURIO_BAR = ResourceLocation.fromNamespaceAndPath(
        PseudocoreCurios.MOD_ID, "curios");

/** Display name for the switch toast (and any future surface). */
public static final String BAR_NAME_KEY = "pseudocore_curios.bar.curios";
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/compat/CuriosBarBridge.java`

The name key resolves through the bar owner's lang file - *Pseudocore
Cores* ships in `pseudocore_curios.lang` - and the id's namespace is the
mod's own, since `ability_hotbar:` would throw.

Registrations are permanent for a session: there is no reload path, because
a registration is code, not data. A stored bar whose `bar_id` was lost on
disk is preserved under `unidentifiedBarId(index)` instead - an identity
that can never collide with a built-in or a registration, so the data is
kept but never wrongly adopted.

## Scopes

A scoped ability belongs to exactly one **registered** bar: it is rejected for assignment on any other bar and refused activation outside it. Undeclared abilities are unaffected - no scope means freely assignable everywhere, the default.

```java
public static void register(ResourceLocation abilityId, ResourceLocation barId) {
...
public static Optional<ResourceLocation> scopeOf(ResourceLocation abilityId) {
...
public static boolean isInScope(ResourceLocation abilityId, @Nullable ResourceLocation targetBar) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/AbilityBarScopes.java` (abridged - each method's javadoc and body sit between the signatures)

`register` is setup-time and loud: a null id throws, a bar id that is not a registered hotbar throws (built-ins are deliberately unreachable - scoping to a registered bar only is the structural form of that non-goal), and an already-scoped ability throws whether the repeat is a duplicate or a contradiction. `isInScope` is the query every consumer filters with: an unscoped ability passes everywhere, a scoped one only on its own bar, and a null target never matches a scope.

Consumers: the server-side assignment check, the activation guard (an out-of-scope activation answers `REFUSED_UNAVAILABLE`, wired into core's eligibility chain so it holds however the activation arrives), and the menu's row filter, which omits a scoped ability for every out-of-scope target bar.

Example - the two real scope declarations in the pack. pseudocore-curios
scopes its press verb to its own bar so the slot-to-core mapping cannot
leak:

```java
HotbarContentProviders.registerContentBar(CURIO_BAR, BAR_NAME_KEY);
AbilityBarScopes.register(AbilityCoreBridge.PRESS_ID, CURIO_BAR);
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/compat/CuriosBarBridge.java`

ability-iss scopes its cast verb in the same breath as its lower-level bar
registration:

```java
HotbarRegistry.register(CURIO_BAR, BAR_NAME_KEY, false);
AbilityBarScopes.register(CAST_ID, CURIO_BAR);
```

Source: ability-iss, `src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java`

Both calls sit after the bar registration on purpose: `register` validates
that the bar exists, and both would throw on a repeat. The query half is
one line on the consumer side - the guard's pure decision:

```java
return AbilityBarScopes.scopeOf(abilityId)
        .filter(scope -> !scope.equals(activeBar))
        .map(scope -> ActivationResult.refused(ActivationOutcome.REFUSED_UNAVAILABLE));
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreScopeCompat.java`

## Menu tabs

Tabs are **registered, not derived** - a provider declares them or declares none; the menu never invents them from id namespaces.

```java
@FunctionalInterface
public interface TabContent {
...
    java.util.Collection<ResourceLocation> entries(@Nullable net.minecraft.world.entity.player.Player player);
...
}
...
public record CategoryTab(ResourceLocation id, String displayNameKey,
        @Nullable ResourceLocation iconId, @Nullable ItemStack icon,
        ResourceLocation category, @Nullable List<String> subCategoryOrder,
        @Nullable TabContent content) {
...
public static void register(ResourceLocation id, String displayNameKey,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts) {
...
public static void register(ResourceLocation id, String displayNameKey,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts,
        TabContent content) {
...
public static void register(ResourceLocation id, String displayNameKey,
        ResourceLocation iconId, BiPredicate<ResourceLocation, AbilityDefinition> accepts) {
...
public static void register(ResourceLocation id, String displayNameKey, ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts) {
...
public static void register(ResourceLocation id, String displayNameKey,
        @Nullable ResourceLocation iconId, @Nullable ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts) {
...
public static void register(ResourceLocation id, String displayNameKey,
        @Nullable ResourceLocation iconId, @Nullable ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts,
        @Nullable TabContent content) {
...
public static void register(ResourceLocation id, String displayNameKey,
        @Nullable ResourceLocation iconId, @Nullable ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts,
        @Nullable TabContent content, boolean informational) {
...
public static void registerCategoryTabs(List<CategoryTab> tabs) {
...
public static void subCategoryOrder(ResourceLocation tabId, List<String> orderedTags) {
...
public static List<String> subCategoryOrder(ResourceLocation tabId) {
...
public record ChipIcon(@Nullable ResourceLocation iconId, @Nullable ItemStack icon) {
...
public static void subCategoryIcon(String typeTag,
        @Nullable ResourceLocation iconId, @Nullable ItemStack icon) {
...
public static Optional<ChipIcon> subCategoryIcon(String typeTag) {
...
public static void removeSubCategoryIcon(String typeTag) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuTabs.java` (abridged - each member's javadoc and body sit between the signatures, in file order; the register overloads delegate to the full declaration)

Call at setup: a null id, a blank display name key or a null membership throws, a duplicate id throws. Both icon forms may ride together on the four-argument-with-both form: the stack is the draw preference and the sprite the fallback for stacks whose baked model renders nothing in any vanilla GUI context (skill books' study book empties every GUI render through its `applyTransform`) - when neither produces pixels the tab stays text-only, never a broken box. The strip renders in registration order as **Icon/Item Stack + Text**; membership narrows the query alongside every other filter (the `menu.lastTab` preference, unknown ids falling back to All). A provider whose abilities are exclusive to its own hotbars registers nothing: no strip, pool unfiltered.

**Tab content rides a handler** (owner's directive): `TabContent.entries(player)` lets the registering mod name its tab's current entries per player - the screen resolves those ids against core's definitions (unknown ids drop, never invent), and visibility plus the tab's `accepts` still narrow on top. A null content means the classic global pool. The player is null only for unknown contexts, so a handler must answer with what it knows unconditionally.

**Informational tabs never slot**: register with the final `informational` flag and every row becomes inert to press, drag, toggle and cycle - the pane still follows the hover, so the tab reads as pure information (the iss found-spells shape).

**`registerCategoryTabs`** is the generalised family (tensura's Skills/Magic/Battlewill and iss' spells tabs abstracted): one `CategoryTab` per category carries the membership (`definition.category()` equality), optional sprite/stack icons, an optional `type:` strip order (recorded exactly like `subCategoryOrder`) and an optional content handler - any mod can register and expand the family. A tab id, name key or category missing throws.

`subCategoryOrder(tabId, orderedTags)` declares the tab's subcategory-strip order next to its registration: listed `type:` tags draw first in the declared order, present-but-unlisted tags follow alphabetically, and a listed tag the pool never has is skipped (order slots may be reserved for categories expected later). Null id or list throws; one order per tab (last declaration wins); the declaration is dropped with the tab by `remove`. The ordered variant is `MenuQuery.subTypeTags(pool, declaredOrder)`.

`subCategoryIcon(typeTag, iconId, stack)` gives a `type:` chip the tabs' identifier contract (owner: icons for the subcategory tabs): the stack draws when it renders in a GUI, the sprite is its fallback, neither resolves to a text-only chip - never a broken box (`ChipIcon` holds both forms; the stack is copied on registration). One icon per tag, the last declaration wins (mirroring the order rule); a blank tag or an icon with neither identifier throws; `removeSubCategoryIcon(typeTag)` drops it for tests and reloads. Resource costs read the same localisation pattern through `MenuLabels.resource(...)`: the provider's `ability_hotbar.resource.<ns>.<path>` key when translated, else the prettified path - the provider ships the plural/currency wording in its own lang.

Example - the three-tab registration with ARR icons and item-stack
preference, verbatim from the Tensura provider's linkable half:

```java
static void registerAll() {
    registerTab(SKILLS_TAB, "ability_tensura.tab.skills", SKILL_ICON,
            borrowedTabIcon("ultimate"), inCategory("tensura", "skill"));
    registerTab(MAGIC_TAB, "ability_tensura.tab.magic", MAGIC_ICON,
            borrowedTabIcon("magic_spiritual"), inCategory("tensura", "magic"));
    registerTab(BATTLEWILL_TAB, "ability_tensura.tab.battlewill", BATTLEWILL_ICON,
            manualIcon(), inCategory("tensura", "battlewill"));
}
```

Source: ability-tensura, `src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraMenuTabs.java`

Each tab prefers an item icon (the Skill Study Books creative-tab icons for
skills and magic, the `tensura:battlewill_manual` item for battlewills) and
falls back to ARR's own tab sprite whenever the item cannot be resolved -
the headless-fixture case included. The helper that expresses that
preference degrades, never throws:

```java
private static void registerTab(ResourceLocation id, String displayNameKey,
        ResourceLocation fallbackSprite, ItemStack preferred,
        java.util.function.BiPredicate<ResourceLocation,
                org.bitwisemadness.abilitycore.api.AbilityDefinition> accepts) {
    if (preferred != null && !preferred.isEmpty()) {
        MenuTabs.register(id, displayNameKey, fallbackSprite, preferred, accepts);
    } else {
        MenuTabs.register(id, displayNameKey, fallbackSprite, accepts);
    }
}
```

Source: ability-tensura, `src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraMenuTabs.java`

The membership half is a pure predicate over the definition's category - no
upstream reads at query time:

```java
private static java.util.function.BiPredicate<ResourceLocation,
        org.bitwisemadness.abilitycore.api.AbilityDefinition> inCategory(
        String namespace, String path) {
    ResourceLocation category = ResourceLocation.fromNamespaceAndPath(namespace, path);
    return (id, definition) -> definition.category().equals(category);
}
```

Source: ability-tensura, `src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraMenuTabs.java`

Example - the empty-registry default, as ability-iss and pseudocore-curios
practice it: both providers keep their abilities exclusive to their own
content bars, so neither calls `MenuTabs` at all. The strip shows only
*All* and their pools stay unfiltered; their abilities reach the menu
through scope and visibility instead (the spellbook bar's cast verb is
declared never-visible, since it exists only on its own bar). Registering
nothing is a first-class choice, not an omission.

## Query layer

Pure and headless: definitions, ids and resolved names go in, filtered lists come out - no screen, no discovery calls, no config.

```java
public static List<String> providers(Map<ResourceLocation, AbilityDefinition> entries) {
...
public static final String SUBCATEGORY_PREFIX = "type:";
...
public static List<String> subCategories(Map<ResourceLocation, AbilityDefinition> entries,
        ResourceLocation category) {
...
public static List<String> subTypeTags(Map<ResourceLocation, AbilityDefinition> entries) {
...
public record CategoryStep(@Nullable ResourceLocation category, @Nullable String subTag) {
...
public static List<ResourceLocation> categories(Map<ResourceLocation, AbilityDefinition> entries) {
...
public static List<CategoryStep> categorySteps(
        Map<ResourceLocation, AbilityDefinition> entries) {
...
public static List<String> tags(Map<ResourceLocation, AbilityDefinition> entries) {
...
public record Entry(ResourceLocation id, AbilityDefinition definition) {
...
public static List<ResourceLocation> manageableBars(int window,
        List<HotbarRegistration> registrations) {
...
public static List<Entry> visibleEntries(Map<ResourceLocation, AbilityDefinition> entries,
        ResourceLocation targetBar, @Nullable String searchText,
        @Nullable ResourceLocation category, @Nullable String subTag,
        @Nullable String tag, @Nullable String provider,
        Function<AbilityDefinition, Component> nameOf) {
...
public static List<Entry> visibleEntries(Map<ResourceLocation, AbilityDefinition> entries,
        ResourceLocation targetBar, @Nullable String searchText,
        @Nullable ResourceLocation category, @Nullable String subTag,
        @Nullable String tag, @Nullable String provider,
        Predicate<ResourceLocation> unlocked,
        BiPredicate<ResourceLocation, AbilityDefinition> tabFilter,
        Function<AbilityDefinition, Component> nameOf) {
...
public static Map<ResourceLocation, AbilityDefinition> visiblePool(
        Map<ResourceLocation, AbilityDefinition> entries, @Nullable Player player) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/client/MenuQuery.java` (abridged - the javadoc and bodies sit between the signatures; the middle `visibleEntries` overload, which adds only the `unlocked` predicate, is omitted)

- `manageableBars(window, registrations)` - the built-in window, then every registered assignable bar in registration order. Non-assignable registrations are excluded, and there is deliberately no emptiness input: an empty bar can never be hidden here (skip-empty is a cycling rule).
- `visibleEntries(...)` - AND across scope, the unlock predicate, provider namespace, tab membership, category, `type:` subcategory, tag and a case-insensitive search over the resolved display name. Blank text and a null filter each mean "no filter". Rows return in the deterministic default order **provider -> category -> lowest tag -> id**, stable across reloads regardless of registration or map order. The screen passes null for provider, category and tag now that the chip filters are gone - the registered tab and the subcategory tab carry the narrowing.
- `visiblePool(entries, player)` - the pool after core's menu-visibility contract: ids whose handler hides them drop out, undeclared ids stay (unknown never hides). Feed it to every menu query so rows and the tab strips can never disagree about what exists.
- `subTypeTags(entries)` - every `type:` subcategory with entries in the pool, sorted: the subcategory tab strip's tabs. The screen pre-filters the pool by the selected tab, so the strip only ever offers subcategories with entries under that tab.
- `providers`, `categories`, `tags`, `subCategories`, `categorySteps` - the query layer's sorted vocabulary helpers; `categorySteps` is the hierarchical cycle (the "any" position, then each category with its `type:` subcategory steps). The chips that cycled them are gone from the screen, but the helpers stay part of the API.

Example - the screen's actual query, verbatim (visibility already applied
to the pool it passes, unlock greyed at draw, the selected tab's membership
as the last filter):

```java
MenuTabs.MenuTab tab = selectedTab == null ? null
        : MenuTabs.get(selectedTab).orElse(null);
return MenuQuery.visibleEntries(menuPool(), selectedBar,
        searchBox == null ? "" : searchBox.getValue(), null, subCategoryFilter,
        null, null,
        id -> true,
        tab == null ? null : tab.accepts(),
        definition -> Component.translatable(definition.displayNameKey()));
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/client/AbilityMenuScreen.java`

Example - the default order as code, verbatim: provider namespace, then
category, then the alphabetically lowest tag, then the id.

```java
/** provider -> category -> lowest tag -> id: the deterministic default order (#142). */
private static final Comparator<Entry> DEFAULT_ORDER = Comparator
        .comparing((Entry entry) -> entry.id().getNamespace())
        .thenComparing(entry -> entry.definition().category())
        .thenComparing(entry -> entry.definition().tags().stream().sorted()
                .findFirst().orElse(""))
        .thenComparing(Entry::id);
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/client/MenuQuery.java`

## Integration seams

`compat/` holds the three bridges to `tensura-ability-core`. Each is loaded only behind a `ModList.isLoaded("ability_core")` guard at its call site, so core's types never resolve on a core-less runtime:

```java
public static boolean isPresent() {
...
public static void activate(ResourceLocation abilityId, ActivationSource source, int slot,
        @Nullable UUID target, @Nullable String mode) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreActivationCompat.java` (abridged - the javadoc and bodies sit between the signatures)

```java
public static void register() {
...
public static Optional<ActivationResult> refusalFor(ResourceLocation abilityId,
        ResourceLocation activeBar) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreScopeCompat.java` (abridged - the registered rule's body and the javadoc sit between these)

```java
public static void register() {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreSyncCompat.java`

`activate` forwards a resolved activation intent to core's serverbound payload - the client never holds activation authority. An optional target hint rides in core's target vocabulary (`kind=entity`, `params=entity=<uuid>`); a null hint writes the absent-hint wire form, so untagged activations are byte-identical to one with no hint. `CoreSyncCompat` subscribes the bar snapshot sender to core's lifecycle sync signal, and `CoreScopeCompat` registers the scope rule on core's eligibility chain (rules run in registration order; a refusal short-circuits). Optional provider mods (`tensura`, `irons_spellbooks`, `ability_tensura`) gate behind `ModList.isLoaded` the same way; a missing provider disables only its own features.

Example - the mod constructor's guard, the one place the bridges are
allowed to load from:

```java
// CoreSyncCompat and the #90 scope guard register only when core is
// present, so their core references never resolve on a core-less
// runtime - the optional-runtime invariant.
if (ModList.get().isLoaded("ability_core")) {
    CoreSyncCompat.register();
    CoreScopeCompat.register();
}
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/AbilityHotbar.java`

Example - the sync bridge in full: one subscription, one sender.

```java
/** Subscribes the snapshot sender to core's lifecycle sync signal. */
public static void register() {
    NeoForge.EVENT_BUS.addListener(CoreSyncCompat::onSyncNeeded);
}

private static void onSyncNeeded(AbilitySyncNeededEvent event) {
    BarStateSync.sendSnapshot(event.player());
}
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreSyncCompat.java`

Consumer mods follow the same shape: types from hotbar or core appear only
inside methods whose callers gate on the presence check, so the optional
dependency stays optional (the guarded branch never links the call when the
mod is absent).

## What an ability provider should declare

This mod does not own ability data - it reads core's contracts. The declarations that change what the bar and menu show:

- **Unlocks** - core's unlock answer is read through the never-guess rule: `public static boolean provenUnlearned(Optional<Boolean> learned)` returns true only when core explicitly answered `false`. An empty answer (undeclared id, abstaining provider) is *unknown*, and unknown never hides a menu row and never blocks a slotting - the failure mode of guessing is locking players out of abilities they hold. Losing a unlock clears the slot server-side, one log line per cleared id.
- **Availability** - cooldown and resource overlays on slots come from core's per-ability availability tuple. A content bar may answer **per cell** instead by opting into `availabilityFor(player, index)`; returning null leaves the global tuple unchanged, and a throw falls back to it.
- **Presentations** - the menu's detail pane (live fields, progress meters, toggle line) comes from core's presentation providers for the ability id; the rows carry no inline value strip, so mastery and progress live only in the pane. Nothing is invented here if a provider declares none.
- **Visibility** - abilities core's visibility contract hides never list at all; the tab strip and the subcategory tabs agree with the rows because all of them read the same filtered pool.
- **Costs** - boundary, not declaration: this repo only fires activation intents and displays core's refusal outcomes. Validation, charging, providers and consumers all live in `tensura-ability-core`'s pipeline; no resource imports or cost math here, ever.

The core-side contracts those bullets name, verbatim from
`tensura-ability-core`:

```java
@FunctionalInterface
public interface UnlockProvider {
...
    Optional<Boolean> learnedFor(@Nullable Player player, ResourceLocation abilityId);
...
public static void declare(ResourceLocation abilityId, UnlockProvider provider) {
...
public static Optional<Boolean> isLearned(@Nullable Player player, ResourceLocation abilityId) {
```

Source: ability-core, `src/main/java/org/bitwisemadness/abilitycore/api/AbilityUnlocks.java` (abridged - the javadoc and bodies sit between these)

```java
public static void declare(ResourceLocation abilityId, AvailabilityProvider provider) {
...
public static Optional<AbilityAvailability> availabilityFor(@Nullable Player player, ResourceLocation abilityId) {
```

Source: ability-core, `src/main/java/org/bitwisemadness/abilitycore/api/AvailabilityProviders.java` (abridged - the javadoc and bodies sit between these)

```java
public record AbilityAvailability(
        Metric<Double> cooldown,
        Metric<ResourceCost> cost,
        AvailabilityState availability) {
...
public static AbilityAvailability allUnknown() {
```

Source: ability-core, `src/main/java/org/bitwisemadness/abilitycore/api/AbilityAvailability.java` (abridged - the compact-constructor body and `allUnknown`'s body sit between these)

`isLearned` and `availabilityFor` degrade a contract-violating null to
unknown / all-unknown with one logged warning, so a buggy provider renders
nothing rather than lying. Each registry holds exactly one provider per
ability id; a duplicate declaration throws.

Presentations and visibility follow the same declare pattern:

```java
public static void declare(ResourceLocation abilityId, PresentationProvider provider) {
```

Source: ability-core, `src/main/java/org/bitwisemadness/abilitycore/api/PresentationProviders.java`

```java
public record PresentationField(String labelKey, Kind kind, String value, float progress) {
...
    public static PresentationField text(String labelKey, String value) {
...
    public static PresentationField progress(String labelKey, float fraction, String valueText) {
```

Source: ability-core, `src/main/java/org/bitwisemadness/abilitycore/api/PresentationField.java` (abridged - the compact constructor and javadoc sit between these)

```java
@FunctionalInterface
public interface VisibilityHandler {
    boolean visible(@Nullable Player player, ResourceLocation abilityId);
}
...
public static final VisibilityHandler ALWAYS = (player, abilityId) -> true;
...
public static final VisibilityHandler NEVER = (player, abilityId) -> false;
...
public static void declare(ResourceLocation abilityId, VisibilityHandler handler) {
```

Source: ability-core, `src/main/java/org/bitwisemadness/abilitycore/api/VisibilityHandlers.java` (abridged - the javadoc and bodies sit between these)

Example - the Tensura provider declaring its mastery presentation, mapped
live from ARR/ManasCore at the provider boundary:

```java
public static void declare(ResourceLocation abilityId) {
    PresentationProviders.declare(abilityId, TensuraPresentations::present);
}
...
public static AbilityPresentation present(@Nullable Player player, ResourceLocation abilityId) {
    if (player == null) {
        return base();
    }
    ManasSkillInstance instance =
            SkillAPI.getSkillsFrom(player).getSkill(abilityId).orElse(null);
    if (instance == null) {
        return base(); // unlearned (the menu filters it) or not one of ours
    }
    return new AbilityPresentation(toggleFor(player, instance), masteryFields(instance));
}
```

Source: ability-tensura, `src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraPresentations.java` (abridged - the provider's javadoc sits between the two methods)

Nothing is guessed: no instance, a non-positive maximum, or a skill that
cannot be toggled all present the unchanged base row.

Example - ability-iss wiring its whole cast verb in one handler-registration
block: handler, availability projection, per-spell cooldown owner, unlock
answer and visibility, verbatim:

```java
public static void registerHandlers() {
    if (handlersRegistered) {
        return;
    }
    handlersRegistered = true;
    AbilityCore.HANDLERS.register(CAST_ID, SpellbookBarBridge::cast, ChargingModel.NATIVE);
    AvailabilityProviders.declare(CAST_ID, SpellbookBarBridge::availability);
    // Cooldown defers to each spell's own window (core's HANDLER
    // contract, alpha.45): the request's cell names the spell, so
    // ISS's per-spell state gates - never an ability-global guess.
    CooldownOwners.declareHandler(CAST_ID, SpellbookBarBridge::cooldownRemaining);
    // The unlock contract's read seam (core#117): having the cast
    // ability IS wearing a book with a castable spell - hotbar#135's
    // menu and assignment validation ask core instead of ISS.
    AbilityUnlocks.declare(CAST_ID, (player, id) -> player == null
            ? Optional.empty()
            : Optional.of(hasCastableBook(player)));
    // Menu visibility (core#124): cast exists only on the spellbook
    // bar it is scoped to - a provider-bar-exclusive ability is never
    // listed by the menu (hotbar#153), scope or no scope.
    VisibilityHandlers.declare(CAST_ID, VisibilityHandlers.NEVER);
}
```

Source: ability-iss, `src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java`

The comments are the file's own; they record which core contract each
line serves. The availability projection that rides with it reports
honestly: cooldown is per-spell in ISS, so the ability-global tuple is
`Metric.unknown()` for both metrics and the availability verdict is the
one fact the provider can prove (a castable book exists or not).

REPO.md is the canonical record of these boundaries. Contracts owned by `tensura-ability-core` live there.

Signatures on this page are copied verbatim from `src/main/java/org/bitwisemadness/abilityhotbar/`.

## Related pages

- [Content bars](Content-Bars) - the content-bar half of this page.
- [Styles](Styles) - registration mechanics for both style systems.
- [API surface](Api-Surface) - every public signature on one standing page.
- [Config reference](Config-Reference) - client and server options.
