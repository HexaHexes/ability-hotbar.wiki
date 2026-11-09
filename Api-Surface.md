# API surface

> **Audience:** developer

Ability Hotbar's public seams, as a standing reference: the exact signatures
an addon compiles against, what each parameter means, and what fails loudly.
Every signature is copied verbatim from
`src/main/java/org/bitwisemadness/abilityhotbar/` in the
[ability-hotbar repo](https://github.com/HexaHexes/ability-hotbar); where a
contract belongs to `tensura-ability-core`, that is stated. The features
behind these seams are described on their own pages: [Content
bars](Content-Bars), [Developer guide](Developer-Guide), [Styles](Styles).

All registrations share one shape: setup-time calls, loud ownership. A null
id, a blank display name key or a duplicate id throws
`IllegalArgumentException` or `IllegalStateException` at registration -
never a silent overwrite and never a silent shadow. The registration order
is load-bearing in two places: styles before the bars that use them, and a
bar before the scope declaration or provider that validates it.

## HotbarRegistry - bar registration

```java
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable) {
...
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable,
        BarTextures textures) {
...
public static Optional<HotbarRegistration> get(ResourceLocation id) {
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
...
public static ResourceLocation unidentifiedBarId(int index) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarRegistry.java` (abridged - each method's javadoc and body sit between the signatures; the table below carries the contracts)

| Parameter / return | Contract |
|---|---|
| `id` | Stable namespaced identity. The `ability_hotbar:` namespace is reserved for built-ins and throws. |
| `displayNameKey` | Non-blank translation key for the bar's name (menu chip, switch toast). Blank throws. |
| `assignable` | Whether players may assign abilities to the bar. `false` makes it a content bar: never listed in the menu, no attachment state of its own. |
| `textures` | Optional sprite overrides; null becomes `BarTextures.DEFAULT` (vanilla). |
| `all()` | Every registration in registration order - the cycle set's tail. |
| `isAssignable(id)` | Built-ins (`ability_hotbar:bar_N`) are implicitly assignable; registered bars answer with their flag; unknown ids are not assignable. |
| `builtinIndex(id)` | The `N` of a `bar_N` id, or `-1` when the id is not a built-in or the digits do not fit an int (fail-closed). |

`unidentifiedBarId(index)` is the schema-v3 recovery id for a stored bar
whose `bar_id` was lost: an identity that can never collide with a built-in
or a registration, so the data is preserved but never wrongly adopted.

Example - registering an assignable bar (the registry test's fixture:
`EXTRA` is `otherpack:extra`):

```java
HotbarRegistration registration = HotbarRegistry.register(EXTRA, "otherpack.bar.extra", true);
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/registry/HotbarRegistryTest.java`

Example - the built-in id pattern the registry answers for:

```java
ResourceLocation barId = HotbarRegistry.builtinBarId(0); // ability_hotbar:bar_0
```

## HotbarContentProviders and HotbarContentProvider - content bars

```java
public static void register(ResourceLocation barId, HotbarContentProvider provider) {
...
public static void registerContentBar(ResourceLocation barId, String displayNameKey) {
...
public static void registerContentBar(ResourceLocation barId, String displayNameKey,
        ResourceLocation styleId) {
...
public static void registerContentBar(ResourceLocation barId, String displayNameKey,
        BarTextures textures) {
...
public static Optional<HotbarContentProvider> get(ResourceLocation barId) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/content/HotbarContentProviders.java` (abridged - each method's javadoc and body sit between the signatures, in file order)

| Parameter | Contract |
|---|---|
| `barId` | A registered, non-assignable bar for `register(barId, provider)`; a fresh id for `registerContentBar`, which registers it as non-assignable itself. Every misuse message carries the id. |
| `displayNameKey` | Non-blank translation key. |
| `styleId` | A style already registered with `HotbarStyles`. An unknown id throws `IllegalArgumentException` carrying both ids - register styles before the bars that use them. |
| `textures` | Direct sprite overrides; null becomes vanilla. |

`registerContentBar` is idempotent: an identical second call is a no-op
(mod setup may run more than once); the same id with a different name key
or different textures throws. **There is no provider-supplier parameter, by
design** (hotbar#120): a supplier argument links its target class at the
call site on both distributions, so a client-reading provider would crash a
dedicated server with a `BootstrapMethodError` before the helper ran. The
provider half stays in the caller's dist-gated `register` call.

The provider interface itself:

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

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/content/HotbarContentProvider.java` (abridged - each method's javadoc and default body sit between the signatures; the contracts are tabled on [Content bars](Content-Bars))

Per-method contracts, including the guard behaviour, are tabled on
[Content bars](Content-Bars). Registration is callable on both
distributions; invocation is client-only - a dedicated server never runs a
provider.

Example - the one-call helper plus the dist-gated provider half
(pseudocore-curios' curios bar):

```java
HotbarContentProviders.registerContentBar(CURIO_BAR, BAR_NAME_KEY);
AbilityBarScopes.register(AbilityCoreBridge.PRESS_ID, CURIO_BAR);
if (FMLEnvironment.dist == Dist.CLIENT) {
    HotbarContentProviders.register(CURIO_BAR, new CuriosBarContentProvider());
}
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/compat/CuriosBarBridge.java`

Example - the lower-level two-call form, used where the mod wants the
registration record itself (ability-iss' spellbook bar):

```java
HotbarRegistry.register(CURIO_BAR, BAR_NAME_KEY, false);
AbilityBarScopes.register(CAST_ID, CURIO_BAR);
if (FMLEnvironment.dist == Dist.CLIENT) {
    HotbarContentProviders.register(CURIO_BAR, new SpellbookBarContentProvider());
}
```

Source: ability-iss, `src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java`

## AbilityBarScopes - ability-to-bar scope

```java
public static void register(ResourceLocation abilityId, ResourceLocation barId) {
...
public static Optional<ResourceLocation> scopeOf(ResourceLocation abilityId) {
...
public static boolean isInScope(ResourceLocation abilityId, @Nullable ResourceLocation targetBar) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/AbilityBarScopes.java` (abridged - each method's javadoc and body sit between the signatures)

| Parameter | Contract |
|---|---|
| `abilityId` | The scoped ability. Null throws. |
| `barId` | Must be a **registered** hotbar - built-ins are deliberately unreachable, scoping to a registered bar only is the structural form of that non-goal. Null or unregistered throws. |
| repeat calls | A second `register` for the same ability throws whether it is the same bar (duplicate) or a different one (contradiction). |
| `targetBar` | The bar being asked about; a null target never matches a scope. |

`isInScope` is the query every consumer filters with: an unscoped ability
passes everywhere (the default), a scoped one only on its own bar. The
server-side assignment check, the activation guard and the menu's row
filter all read it.

Example - a press verb scoped so it cannot leak off its bar:

```java
public static final ResourceLocation CURIO_BAR = ResourceLocation.fromNamespaceAndPath(
        PseudocoreCurios.MOD_ID, "curios");
...
AbilityBarScopes.register(AbilityCoreBridge.PRESS_ID, CURIO_BAR);
```

Source: pseudocore-curios, `src/main/java/org/bitwisemadness/pseudocore/curios/compat/CuriosBarBridge.java` (abridged - the bridge's name-key constant, javadoc and the bar registration between them)

Example - the cast verb scoped to the spellbook bar, in the same breath as
the bar registration:

```java
HotbarRegistry.register(CURIO_BAR, BAR_NAME_KEY, false);
AbilityBarScopes.register(CAST_ID, CURIO_BAR);
```

Source: ability-iss, `src/main/java/org/bitwisemadness/abilityiss/compat/SpellbookBarBridge.java`

## MenuTabs - menu tab registration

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
public static List<MenuTab> all() {
...
public static Optional<MenuTab> get(ResourceLocation id) {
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

| Parameter | Contract |
|---|---|
| `id` | Stable namespaced tab id, in the registering mod's namespace. Null throws; a duplicate id throws. |
| `displayNameKey` | The tab's translation key (the provider's own). Blank throws. Untranslated, the key's last segment is prettified. |
| `iconId` | A texture path (with or without `.png`) or a bare GUI-sprite name. Drawn when the resource resolves; on the both-forms overload it is the fallback whenever the stack's baked model renders nothing in a GUI. A tab whose icons produce no pixels renders text-only, never a missing-texture box. |
| `icon` | An item stack; stored stacks are copied. The draw preference when both forms ride together - the sprite takes over only where the stack's baked model renders nothing (skill books' study book). |
| `accepts` | Membership over `(id, definition)`: pure predicates, no upstream reads at query time. Null throws. |
| `content` | Live content handler, or null (the classic global pool). `entries(player)` names the ids the tab currently lists; the screen resolves them against core's definitions, unknown ids drop, and `accepts` narrows on top. Null player means an unknown context - answer only with what is known unconditionally. |
| `informational` | When true, every row is inert to press, drag, toggle and cycle - the pane still follows the hover, so the tab reads as pure information. |

Tabs are registered, not derived - the menu never invents them from id
namespaces. The strip renders in registration order, and a provider whose
abilities are exclusive to its own hotbars registers nothing (ability-iss
and pseudocore-curios do exactly that).

Example - the three-tab registration with item icons and sprite fallbacks:

```java
registerTab(SKILLS_TAB, "ability_tensura.tab.skills", SKILL_ICON,
        borrowedTabIcon("ultimate"), inCategory("tensura", "skill"));
registerTab(MAGIC_TAB, "ability_tensura.tab.magic", MAGIC_ICON,
        borrowedTabIcon("magic_spiritual"), inCategory("tensura", "magic"));
registerTab(BATTLEWILL_TAB, "ability_tensura.tab.battlewill", BATTLEWILL_ICON,
        manualIcon(), inCategory("tensura", "battlewill"));
```

Source: ability-tensura, `src/main/java/org/bitwisemadness/abilitytensura/gate/TensuraMenuTabs.java`

Example - the plain-text overload, when a tab needs no icon at all (the
tabs test's fixture: `TAB` is `tensura:skills`, `ALL` accepts
everything):

```java
MenuTabs.register(TAB, "tensura.tab.skills", ALL);
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/registry/MenuTabsTest.java`

## MenuStyles - menu skin registration

```java
public static final ResourceLocation BUILT_IN =
        ResourceLocation.fromNamespaceAndPath("ability_hotbar", "trs_saodark");
...
public static void register(ResourceLocation id, String displayNameKey, MenuStyle style) {
...
public static Optional<MenuStyleEntry> get(ResourceLocation id) {
...
public static List<MenuStyleEntry> all() {
...
public static MenuStyle active(String configuredId) {
...
public record MenuStyleEntry(ResourceLocation id, String displayNameKey, MenuStyle style) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuStyles.java` (abridged - the static default registration, javadoc and bodies sit between these)

| Parameter | Contract |
|---|---|
| `id` | Namespaced style id. Null throws; a duplicate throws. |
| `displayNameKey` | Player-facing name on the menu-style pill. Blank throws. |
| `style` | The palette record (below). Null throws. |
| `configuredId` | The raw client preference `menu.style`: a known id resolves, an unknown or malformed value falls back to the built-in, never a crash. |

The shipped default is pre-registered core-owned as
`ability_hotbar:trs_saodark` with the display name key
`ability_hotbar.menu.menustyle_trs_saodark`. The palette record:

```java
public record MenuStyle(int background, int raised, int text, int muted, int accent,
        int action, int dimPercent, int opacityPercent) {
...
    public static final MenuStyle TRS_SAODARK = new MenuStyle(
            0x131D2C, 0x22354A, 0xEAF4FF, 0x95ACC2, 0x67DDED, 0xFFC679, 15, 78);
...
    public static final MenuStyle DEFAULT = TRS_SAODARK;
...
    public static int alpha(int rgb, int percent) {
...
    public int glass(int color) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuStyle.java` (abridged - the javadoc and method bodies sit between these)

`alpha` bakes a percentage into the alpha byte over the low 24 bits (the
synced theme's own formula, kept exact); `glass` is a colour at the style's
panel opacity. `TRS_SAODARK` is the Tensura RPG System `SAO_DARK` palette
(their enum, MIT, recorded with provenance in the record's javadoc);
re-syncing their palette later is a deliberate edit, never an automatic
coupling.

Example - the shipped registration, from the class's own static block:

```java
static {
    // core owns the built-in name; registration order drives the cycler
    STYLES.add(new MenuStyleEntry(BUILT_IN,
            "ability_hotbar.menu.menustyle_trs_saodark", MenuStyle.TRS_SAODARK));
}
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuStyles.java`

Example - a mod's own style, registered at setup (the styles test's
`CUSTOM` fixture, `otherpack:neon_menu`):

```java
MenuStyles.register(CUSTOM, "otherpack.style.neon", MenuStyle.TRS_SAODARK);
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/registry/MenuStylesTest.java`

The palette values are the pack's own choice; the percentages stay in
`0..100` and the screen clamps the alpha bake.

## HotbarStyles and BarTextures - bar texture styles

```java
public record HotbarStyle(ResourceLocation id, String displayNameKey, BarTextures textures) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarStyle.java`

```java
public static void register(ResourceLocation id, String displayNameKey, BarTextures textures) {
...
public static Optional<HotbarStyle> get(ResourceLocation id) {
...
public static Optional<BarTextures> textures(ResourceLocation id) {
...
public static List<HotbarStyle> all() {
...
public static BarTextures effective(HotbarRegistration registration, String rawStyles,
        ResourceLocation barId) {
...
public static String playerStyleId(String rawStyles, ResourceLocation barId) {
...
public static String withStyle(String rawStyles, ResourceLocation barId, @Nullable String styleId) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarStyles.java` (abridged - each method's javadoc and body sit between the signatures; the table below carries the contracts)

| Parameter | Contract |
|---|---|
| `id` | Namespaced style id. Null throws; a duplicate throws. |
| `displayNameKey` | The name on the bar-style cycler. Blank throws. |
| `textures` | The sprite set. Null throws. |
| `registration` | The bar being resolved; its `assignable` flag decides whether a player choice may apply. |
| `rawStyles` | The client preference `menu.barStyles`, a `barId=styleId;...` list - safe because resource-location paths never contain `;` or `=`. |
| `styleId` in `withStyle` | The style to write, or null to drop the entry (the vanilla default); other bars are untouched. |

`effective` holds the whole resolution policy: a player's choice applies to
**assignable bars only** (a content bar keeps its mod's brand) and only
when the style still exists; anything else returns the registration's
textures, which default to vanilla. A stale or unparseable entry logs a
debug line and falls back - never a crash.

The texture set:

```java
public record BarTextures(@Nullable ResourceLocation background,
        @Nullable ResourceLocation selection) {
...
    public static final BarTextures DEFAULT = new BarTextures(null, null);
...
    public ResourceLocation backgroundOr(ResourceLocation fallback) {
...
    public ResourceLocation selectionOr(ResourceLocation fallback) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/BarTextures.java` (abridged - the javadoc and method bodies sit between these)

Null halves fall back to the vanilla `hud/hotbar` / `hud/hotbar_selection`.
The sprite atlas recipe is on [Content bars](Content-Bars#bar-texture-recipe).

Example - registering a texture set and pointing a content bar at it (the
registration test's style ritual: `STYLE` is `otherpack:branded`,
`STYLE_TEXTURES` carries the pack's sprite paths):

```java
HotbarStyles.register(STYLE, "otherpack.style.branded", STYLE_TEXTURES);

HotbarContentProviders.registerContentBar(BAR, NAME, STYLE);
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/content/ContentBarRegistrationTest.java`

Example - the preference round-trip the menu performs for an assignable
bar (pure string rewrite, no parsing that can throw) - the styles test's
two-bar fixture, including clearing one bar without touching the other:

```java
String raw = HotbarStyles.withStyle("", ASSIGNABLE, STYLE.toString());
raw = HotbarStyles.withStyle(raw, other, OTHER_STYLE.toString());
assertEquals(STYLE.toString(), HotbarStyles.playerStyleId(raw, ASSIGNABLE));
assertEquals(OTHER_STYLE.toString(), HotbarStyles.playerStyleId(raw, other));

// clearing one bar never touches the other
String cleared = HotbarStyles.withStyle(raw, ASSIGNABLE, null);
assertEquals(null, HotbarStyles.playerStyleId(cleared, ASSIGNABLE));
assertEquals(OTHER_STYLE.toString(), HotbarStyles.playerStyleId(cleared, other));
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/registry/HotbarStylesTest.java`

## MenuQuery - the query layer

Pure and headless: definitions, ids and resolved names go in, filtered
lists come out - no screen, no discovery calls, no config.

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

| Parameter | Contract |
|---|---|
| `entries` | The id-aware pool (`AbilityDiscovery.entries()` from core's discovery API). |
| `targetBar` | The bar section being listed; scope filtering runs against it. |
| `searchText` | Case-insensitive match over the resolved display name; null or blank means no filter. |
| `category` / `subTag` / `tag` | The open vocabulary on `AbilityDefinition`; null means no filter. `subTag` is a `type:`-prefixed tag and is only meaningful with a category. The screen writes only `subTag` (the subcategory tab) - category, tag and provider stay null since the chip filters were removed. |
| `provider` | The id namespace; null means no filter. |
| `nameOf` | Resolves a definition to its display text (the screen resolves translation keys; tests pass literals). |
| `unlocked` | The never-guess gate: ids the predicate rejects never reach the list. |
| `tabFilter` | The selected tab's membership; null is the All tab's "no filter". |
| `window` | The built-in window size (`display.hotbarCount` clamped). |

`visibleEntries` composes AND across scope, the unlock predicate, provider,
tab membership, category, subcategory, tag and search, and returns rows in
the deterministic default order **provider -> category -> lowest tag ->
id**, stable across reloads regardless of registration or map order.
`manageableBars` has deliberately no emptiness input: an empty bar can
never be hidden there (skip-empty is a cycling rule, not a listing rule).
`visiblePool` applies core's menu-visibility contract: ids whose handler
hides them drop out, undeclared ids stay - feed it to every menu query so
rows and the tab strips can never disagree about what exists.
`subTypeTags` lists every `type:` subcategory with entries in the pool it
is given - the subcategory tab strip's tabs, built from the tab-filtered
pool so only subcategories with entries under the selected tab appear.

Example - the query the screen actually runs (visibility already applied
to the pool, unlock greyed at draw, the selected tab's membership as the
last filter):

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

The filters compose AND; a null argument leaves that filter out. Since the
chip filters were removed the screen writes only the subcategory argument
and the registered tab; category, tag and provider stay null, and the pool
it feeds has already been through `visiblePool`.

Example - the subcategory strip's tabs, straight from the screen:

```java
/**
 * The subcategory tags with entries under the current tab (the strip's
 * tabs), in the tab's declared order when it declared one - listed
 * tags first, the rest alphabetical (the owner's reorder brief).
 */
private List<String> subTypeTags() {
    List<String> order = selectedTab == null ? List.of()
            : MenuTabs.subCategoryOrder(selectedTab);
    return MenuQuery.subTypeTags(tabPool(), order);
}
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/client/AbilityMenuScreen.java`

## compat/ - the core bridges

The three bridges to `tensura-ability-core` load only behind a
`ModList.isLoaded("ability_core")` guard at their call sites, so core's
types never resolve on a core-less runtime:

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

| Member | Contract |
|---|---|
| `isPresent()` | True when `ability_core` is loaded and activation can be routed through it. Callers must gate on it. |
| `activate(...)` | Forwards a resolved activation intent to core's serverbound payload - the client never holds activation authority. `slot` is the hotbar slot the ability was resolved from, or -1. `target` is the entity the player aims at, or null for no hint; only ever non-null for `targeted`-tagged abilities. `mode` is the slot's validated mode setting, or null. |
| `refusalFor(...)` | The scope guard's decision, pure: an unscoped ability never refuses; a scoped one refuses with `REFUSED_UNAVAILABLE` unless the active bar is its scope bar. |
| `CoreSyncCompat.register()` | Subscribes the bar snapshot sender to core's lifecycle sync signal. |

Example - the scope guard as it joins core's eligibility chain, reading
the hotbar's own attachment for the server-authoritative active bar:

```java
AbilityCore.ELIGIBILITY.register(new EligibilityRule() {
    @Override
    public Optional<ActivationResult> evaluate(ActivationRequest request, ServerPlayer player,
            ActivationContext context) {
        BarState state = player.getData(BarStateAttachments.BAR_STATE);
        return refusalFor(request.abilityId(), state.activeBarId());
    }

    @Override
    public Set<ActivationSource> appliesTo() {
        // Every source: a scoped ability must be on its bar however
        // the activation arrives (direct slot, selected, native, menu).
        return Set.of();
    }
});
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreScopeCompat.java`

Example - the activation forward, showing the target-hint wire vocabulary:

```java
String kind = target == null ? "" : "entity";
String params = target == null ? "" : "entity=" + target;
return new ActivateAbilityPayload(abilityId.toString(), source.wireName(), slot,
        clientStamp, kind, params, mode != null ? mode : "");
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/compat/CoreActivationCompat.java`

A null hint writes blank kind/params, which core reads as "no target
intent" - byte-identical to the request sent before hints existed.

## Where the contracts live

- Ability definitions, unlocks, availability and presentations are core's
  contracts; this mod reads them. The declarations an ability provider
  makes and their exact signatures are on [Developer guide](Developer-Guide)
  under "What an ability provider should declare".
- The registration rules in prose - who may list what, which styles apply
  where - are on [Content bars](Content-Bars), [Developer
  guide](Developer-Guide) and [Styles](Styles).
- [agents/REPO.md](https://github.com/HexaHexes/ability-hotbar/blob/main/agents/REPO.md)
  is the canonical record of these boundaries; where REPO.md and the code
  ever disagree, the code wins and the reference here is updated to match.

## Related pages

- [Developer guide](Developer-Guide) - the features behind these seams and
  the provider declarations core owns.
- [Content bars](Content-Bars) - the content-bar ritual in full.
- [Styles](Styles) - both style systems, player half then developer half.
- [Config reference](Config-Reference) - the preferences these APIs read
  and write.
