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
        BarTextures textures)

public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable)
public static HotbarRegistration register(ResourceLocation id, String displayNameKey, boolean assignable,
        BarTextures textures)
public static List<HotbarRegistration> all()
public static List<HotbarRegistration> assignableBars()
public static boolean isAssignable(ResourceLocation id)
public static boolean isBuiltin(ResourceLocation id)
public static ResourceLocation builtinBarId(int index)
public static int builtinIndex(ResourceLocation id)
```

Rules: the `ability_hotbar:` namespace is reserved for built-ins (registration throws), the display name key must not be blank, and a duplicate id throws `IllegalStateException`. Built-in bars are **not** registered - they have positional ids `ability_hotbar:bar_N` and answer `isAssignable` by pattern; registered bars answer with their flag, and unknown ids are not assignable. The registration list preserves order, which is the cycle set's tail: built-in window first, then registered bars. Content bars are covered in [Content bars](Content-Bars).

## Scopes

A scoped ability belongs to exactly one **registered** bar: it is rejected for assignment on any other bar and refused activation outside it. Undeclared abilities are unaffected - no scope means freely assignable everywhere, the default.

```java
public static void register(ResourceLocation abilityId, ResourceLocation barId)
public static Optional<ResourceLocation> scopeOf(ResourceLocation abilityId)
public static boolean isInScope(ResourceLocation abilityId, @Nullable ResourceLocation targetBar)
```

`register` is setup-time and loud: a null id throws, a bar id that is not a registered hotbar throws (built-ins are deliberately unreachable - scoping to a registered bar only is the structural form of that non-goal), and an already-scoped ability throws whether the repeat is a duplicate or a contradiction. `isInScope` is the query every consumer filters with: an unscoped ability passes everywhere, a scoped one only on its own bar, and a null target never matches a scope.

Consumers: the server-side assignment check, the activation guard (an out-of-scope activation answers `REFUSED_UNAVAILABLE`, wired into core's eligibility chain so it holds however the activation arrives), and the menu's row filter, which omits a scoped ability for every out-of-scope target bar.

## Menu tabs

Tabs are **registered, not derived** - a provider declares them or declares none; the menu never invents them from id namespaces.

```java
public static void register(ResourceLocation id, String displayNameKey,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts)
public static void register(ResourceLocation id, String displayNameKey,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts, TabContent content)
public static void register(ResourceLocation id, String displayNameKey,
        ResourceLocation iconId, BiPredicate<ResourceLocation, AbilityDefinition> accepts)
public static void register(ResourceLocation id, String displayNameKey, ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts)
public static void register(ResourceLocation id, String displayNameKey,
        ResourceLocation iconId, ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts)
public static void register(ResourceLocation id, String displayNameKey,
        ResourceLocation iconId, ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts, TabContent content)
public static void register(ResourceLocation id, String displayNameKey,
        ResourceLocation iconId, ItemStack icon,
        BiPredicate<ResourceLocation, AbilityDefinition> accepts,
        TabContent content, boolean informational)
public static void registerCategoryTabs(List<CategoryTab> tabs)
public static void subCategoryOrder(ResourceLocation tabId, List<String> orderedTags)
public static List<String> subCategoryOrder(ResourceLocation tabId)
public static void subCategoryIcon(String typeTag, ResourceLocation iconId, ItemStack icon)
public static Optional<ChipIcon> subCategoryIcon(String typeTag)
public static void removeSubCategoryIcon(String typeTag)

// the live-content handler each mod registers for its own tabs
interface TabContent { Collection<ResourceLocation> entries(@Nullable Player player); }

// the generalised provider-family declaration
record CategoryTab(ResourceLocation id, String displayNameKey,
        ResourceLocation iconId, ItemStack icon, ResourceLocation category,
        List<String> subCategoryOrder, TabContent content)
```

Call at setup: a null id, a blank display name key or a null membership throws, a duplicate id throws. Both icon forms may ride together on the four-argument-with-both form: the stack is the draw preference and the sprite the fallback for stacks whose baked model renders nothing in any vanilla GUI context (skill books' study book empties every GUI render through its `applyTransform`) - when neither produces pixels the tab stays text-only, never a broken box. The strip renders in registration order as **Icon/Item Stack + Text**; membership narrows the query alongside every other filter (the `menu.lastTab` preference, unknown ids falling back to All). A provider whose abilities are exclusive to its own hotbars registers nothing: no strip, pool unfiltered.

**Tab content rides a handler** (owner's directive): `TabContent.entries(player)` lets the registering mod name its tab's current entries per player - the screen resolves those ids against core's definitions (unknown ids drop, never invent), and visibility plus the tab's `accepts` still narrow on top. A null content means the classic global pool. The player is null only for unknown contexts, so a handler must answer with what it knows unconditionally.

**Informational tabs never slot**: register with the final `informational` flag and every row becomes inert to press, drag, toggle and cycle - the pane still follows the hover, so the tab reads as pure information (the iss found-spells shape).

**`registerCategoryTabs`** is the generalised family (tensura's Skills/Magic/Battlewill and iss' spells tabs abstracted): one `CategoryTab` per category carries the membership (`definition.category()` equality), optional sprite/stack icons, an optional `type:` strip order (recorded exactly like `subCategoryOrder`) and an optional content handler - any mod can register and expand the family. A tab id, name key or category missing throws.

`subCategoryOrder(tabId, orderedTags)` declares the tab's subcategory-strip order next to its registration: listed `type:` tags draw first in the declared order, present-but-unlisted tags follow alphabetically, and a listed tag the pool never has is skipped (order slots may be reserved for categories expected later). Null id or list throws; one order per tab (last declaration wins); the declaration is dropped with the tab by `remove`. The ordered variant is `MenuQuery.subTypeTags(pool, declaredOrder)`.

`subCategoryIcon(typeTag, iconId, stack)` gives a `type:` chip the tabs' identifier contract (owner: icons for the subcategory tabs): the stack draws when it renders in a GUI, the sprite is its fallback, neither resolves to a text-only chip - never a broken box (`ChipIcon` holds both forms; the stack is copied on registration). One icon per tag, the last declaration wins (mirroring the order rule); a blank tag or an icon with neither identifier throws; `removeSubCategoryIcon(typeTag)` drops it for tests and reloads. Resource costs read the same localisation pattern through `MenuLabels.resource(...)`: the provider's `ability_hotbar.resource.<ns>.<path>` key when translated, else the prettified path - the provider ships the plural/currency wording in its own lang.

## Query layer

Pure and headless: definitions, ids and resolved names go in, filtered lists come out - no screen, no discovery calls, no config.

```java
public static List<String> providers(Map<ResourceLocation, AbilityDefinition> entries)
public static final String SUBCATEGORY_PREFIX = "type:";
public static List<String> subCategories(Map<ResourceLocation, AbilityDefinition> entries,
        ResourceLocation category)
public record CategoryStep(@Nullable ResourceLocation category, @Nullable String subTag)
public static List<ResourceLocation> categories(Map<ResourceLocation, AbilityDefinition> entries)
public static List<CategoryStep> categorySteps(Map<ResourceLocation, AbilityDefinition> entries)
public static List<String> tags(Map<ResourceLocation, AbilityDefinition> entries)
public record Entry(ResourceLocation id, AbilityDefinition definition)

public static List<ResourceLocation> manageableBars(int window,
        List<HotbarRegistration> registrations)

public static List<Entry> visibleEntries(Map<ResourceLocation, AbilityDefinition> entries,
        ResourceLocation targetBar, @Nullable String searchText,
        @Nullable ResourceLocation category, @Nullable String subTag,
        @Nullable String tag, @Nullable String provider,
        Function<AbilityDefinition, Component> nameOf)
// overloads add: Predicate<ResourceLocation> unlocked,
//                BiPredicate<ResourceLocation, AbilityDefinition> tabFilter

public static Map<ResourceLocation, AbilityDefinition> visiblePool(
        Map<ResourceLocation, AbilityDefinition> entries, @Nullable Player player)
```

- `manageableBars(window, registrations)` - the built-in window, then every registered assignable bar in registration order. Non-assignable registrations are excluded, and there is deliberately no emptiness input: an empty bar can never be hidden here (skip-empty is a cycling rule).
- `visibleEntries(...)` - AND across scope, the unlock predicate, provider namespace, tab membership, category, `type:` subcategory, tag and a case-insensitive search over the resolved display name. Blank text and a null filter each mean "no filter". Rows return in the deterministic default order **provider -> category -> lowest tag -> id**, stable across reloads regardless of registration or map order.
- `visiblePool(entries, player)` - the pool after core's menu-visibility contract: ids whose handler hides them drop out, undeclared ids stay (unknown never hides). Feed it to every menu query so rows and the category/tag chips can never disagree about what exists.
- `providers`, `categories`, `tags`, `subCategories`, `categorySteps` - the sorted vocabularies the filter chips cycle through; `categorySteps` is the hierarchical cycle (the "any" position, then each category with its `type:` subcategory steps).

## Integration seams

`compat/` holds the three bridges to `tensura-ability-core`. Each is loaded only behind a `ModList.isLoaded("ability_core")` guard at its call site, so core's types never resolve on a core-less runtime:

```java
// CoreActivationCompat
public static boolean isPresent()
public static void activate(ResourceLocation abilityId, ActivationSource source, int slot,
        @Nullable UUID target, @Nullable String mode)

// CoreScopeCompat
public static void register()
public static Optional<ActivationResult> refusalFor(ResourceLocation abilityId,
        ResourceLocation activeBar)

// CoreSyncCompat
public static void register()
```

`activate` forwards a resolved activation intent to core's serverbound payload - the client never holds activation authority. An optional target hint rides in core's target vocabulary (`kind=entity`, `params=entity=<uuid>`); a null hint writes the absent-hint wire form, so untagged activations are byte-identical to one with no hint. `CoreSyncCompat` subscribes the bar snapshot sender to core's lifecycle sync signal, and `CoreScopeCompat` registers the scope rule on core's eligibility chain (rules run in registration order; a refusal short-circuits). Optional provider mods (`tensura`, `irons_spellbooks`, `ability_tensura`) gate behind `ModList.isLoaded` the same way; a missing provider disables only its own features.

## What an ability provider should declare

This mod does not own ability data - it reads core's contracts. The declarations that change what the bar and menu show:

- **Unlocks** - core's unlock answer is read through the never-guess rule: `public static boolean provenUnlearned(Optional<Boolean> learned)` returns true only when core explicitly answered `false`. An empty answer (undeclared id, abstaining provider) is *unknown*, and unknown never hides a menu row and never blocks a slotting - the failure mode of guessing is locking players out of abilities they hold. Losing a unlock clears the slot server-side, one log line per cleared id.
- **Availability** - cooldown and resource overlays on slots come from core's per-ability availability tuple. A content bar may answer **per cell** instead by opting into `availabilityFor(player, index)`; returning null leaves the global tuple unchanged, and a throw falls back to it.
- **Presentations** - the menu's hover panel (live fields, progress meters, toggle line) and the row's value strip come from core's presentation providers for the ability id. Nothing is invented here if a provider declares none.
- **Visibility** - abilities core's visibility contract hides never list at all; the category, tag and tab chips agree with the rows because both read the same pool.
- **Costs** - boundary, not declaration: this repo only fires activation intents and displays core's refusal outcomes. Validation, charging, providers and consumers all live in `tensura-ability-core`'s pipeline; no resource imports or cost math here, ever.

REPO.md is the canonical record of these boundaries. Contracts owned by `tensura-ability-core` live there.

Signatures on this page are copied verbatim from `src/main/java/org/bitwisemadness/abilityhotbar/`.

## Related pages

- [Content bars](Content-Bars) - the content-bar half of this page.
- [Styles](Styles) - registration mechanics for both style systems.
- [Config reference](Config-Reference) - client and server options.
