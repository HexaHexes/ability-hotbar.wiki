# Styles

> **Audience:** both

There are two independent style systems: how the **ability menu** looks, and which **sprites the bar** wears. Players change both from the menu; mods register new ones at setup.

## For players

### Menu style

The menu's palette and backdrop are one named skin. The **style pill** sits at the right end of the hint line at the bottom of the menu; it appears once a second style is registered (with only the built-in there is nothing to cycle). Clicking it steps through every registered style and back to the built-in, and the current name shows on the pill - *SAO Dark* for the shipped one.

The choice is remembered as a client preference (`menu.style`). An empty value means the built-in; a value that names nothing the game knows falls back to the built-in instead of breaking the menu.

The shipped built-in is a palette sync of Tensura RPG System's default SAO Dark theme: dark blue background and panels, pale text, cyan accent, orange action colour, a light dim on the world behind the screen and a glassy panel opacity. Everything the menu draws - fills, hairlines, meters, text - comes from that one skin, so a registered style replaces the whole look.

Example - the `menu.style` preference after the pill has cycled once and
come back to the shipped skin, in `config/ability_hotbar-client.toml`:

```toml
[menu]
	#The ability menu's style id (empty = the built-in style)
	style = "ability_hotbar:trs_saodark"
```

The id on the pill is the style's registered id, not its display name: the
name *SAO Dark* is the translation of the built-in's display name key.
Emptying the line returns the menu to the built-in.

### Bar texture style

A **style pill** also sits on the header's second line, right side, when the selected bar is one players may assign to and at least one style is registered. It shows the bar's current texture set - *Style: Default* is the vanilla hotbar pair - and clicking cycles: default, then each registered style, then back to default.

The choice is remembered **per bar** as a client preference (`menu.barStyles`, a `barId=styleId;...` list). A bar whose content belongs to a mod keeps that mod's look and shows no cycler; a stale or malformed entry simply falls back to the bar's own textures. Default means the vanilla background and selection sprites.

Example - one bar wearing a mod's texture set and another left vanilla, in
the same preference string:

```toml
[menu]
	#Per-bar hotbar styles as barId=styleId pairs separated by ';' (empty = vanilla default)
	barStyles = "ability_hotbar:bar_0=mymod:ember;ability_hotbar:bar_1=ability_hotbar:vanilla;"
```

Each `barId=styleId` pair names the bar being styled and the style id it
wears; pairs are separated by `;`, and a pair naming a style the game no
longer knows is ignored for that bar - the other bars keep their entries.
The pill writes this line; editing it by hand works the same way.

See [Config reference](Config-Reference) for both preference keys and [Ability menu](Ability-Menu) for where the pills sit.

---

## For developers

### Menu styles

A menu style is palette and rendering parameters as data, so the screen draws through one resolved style instead of one-off colours.

```java
public record MenuStyle(int background, int raised, int text, int muted, int accent,
        int action, int dimPercent, int opacityPercent) {
...
    public static final MenuStyle DEFAULT = TRS_SAODARK;
...
    public static int alpha(int rgb, int percent) {
...
    public int glass(int color) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuStyle.java` (abridged - the javadoc and method bodies sit between these; `TRS_SAODARK` is quoted in full below)

`alpha` bakes a percentage into the alpha byte over the low 24 bits (the synced theme's own formula); `glass` is a colour at the style's panel opacity. `TRS_SAODARK` is the Tensura RPG System `SAO_DARK` palette (their enum, MIT, recorded with provenance): background `0x131D2C`, raised `0x22354A`, text `0xEAF4FF`, muted `0x95ACC2`, accent `0x67DDED`, action `0xFFC679`, dim `15%`, opacity `78%`. Re-syncing their palette later is a deliberate edit, never an automatic coupling.

The shipped values, verbatim from the record:

```java
/** Tensura RPG System's default palette (their SAO_DARK theme). */
public static final MenuStyle TRS_SAODARK = new MenuStyle(
        0x131D2C, 0x22354A, 0xEAF4FF, 0x95ACC2, 0x67DDED, 0xFFC679, 15, 78);
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuStyle.java`

The palette hex literals live in `MenuStyle` only, enforced by a grep
fixture; the one exception is the inert-diagnostic red. A registered style
therefore replaces the whole look, not parts of it.

```java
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

Rules: call `register` at mod setup; a null id or style and a blank display name key throw `IllegalArgumentException`, a duplicate id throws `IllegalStateException` (loud ownership, same contract as bars and tabs). Registration order is the cycler's order. The shipped default is pre-registered core-owned as `ability_hotbar:trs_saodark` with the display name key `ability_hotbar.menu.menustyle_trs_saodark`. The screen resolves the client preference `menu.style` through `active`: a known id resolves, an unknown or malformed value falls back to the built-in, never a crash.

Example - the shipped built-in's registration, verbatim from the class's
static block:

```java
static {
    // core owns the built-in name; registration order drives the cycler
    STYLES.add(new MenuStyleEntry(BUILT_IN,
            "ability_hotbar.menu.menustyle_trs_saodark", MenuStyle.TRS_SAODARK));
}
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/MenuStyles.java`

Example - a mod adding its own skin at setup, so the pill offers another
position (built-in, then every registered style in registration order) -
the styles test's `CUSTOM` fixture, `otherpack:neon_menu`:

```java
MenuStyles.register(CUSTOM, "otherpack.style.neon", MenuStyle.TRS_SAODARK);
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/registry/MenuStylesTest.java`

### Bar texture styles

A hotbar style names a texture set for reuse and presentation.

```java
public record HotbarStyle(ResourceLocation id, String displayNameKey, BarTextures textures) {
```

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarStyle.java`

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

Source: ability-hotbar, `src/main/java/org/bitwisemadness/abilityhotbar/registry/HotbarStyles.java` (abridged - each method's javadoc and body sit between the signatures)

`register` is setup-time and loud: null ids, blank keys or null textures throw `IllegalArgumentException`, a duplicate id throws `IllegalStateException`. Register styles **before** the bars that use them - a content bar naming an unknown style fails loudly with both ids at registration.

`effective` holds the whole resolution policy: a player's choice from the `menu.barStyles` preference applies to **assignable bars only** (a content bar keeps its mod's brand) and only when the style still exists; anything else returns the registration's textures, which default to vanilla. A stale or unparseable entry logs a debug line and falls back - never a crash. `playerStyleId` and `withStyle` parse and rewrite the preference string (`barId=styleId;...` pairs, separated by `;`, safe because resource-location paths never contain `;` or `=`).

Example - registering a texture set and pointing a content bar at it by
id, in setup order (style first, bar second) - the registration test's
style ritual (`STYLE` is `otherpack:branded`, `BAR` is `otherpack:content`):

```java
HotbarStyles.register(STYLE, "otherpack.style.branded", STYLE_TEXTURES);

HotbarContentProviders.registerContentBar(BAR, NAME, STYLE);
```

Source: ability-hotbar, `src/test/java/org/bitwisemadness/abilityhotbar/content/ContentBarRegistrationTest.java`

The same pair in the other order fails loudly at the bar registration,
naming both ids.

Example - the sprite atlas recipe the two ids must satisfy: ship the png
files and add a directory source for the namespace in the atlas JSON.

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

The atlas file is the data-driven registration vanilla's own sprites use;
the ids resolve through the GUI atlas (`blitSprite`), so a texture that is
shipped but not sourced in the atlas renders the vanilla fallback. The
full sprite recipe with the resolution rules: [Content bars](Content-Bars).

Sprite ids and the GUI-atlas recipe: [Content bars](Content-Bars). Or register a texture set directly with `BarTextures`.

## Related pages

- [Content bars](Content-Bars) - picking a style at content-bar registration.
- [Developer guide](Developer-Guide) - the registration APIs these signatures belong to.
- [API surface](Api-Surface) - the standing signature reference for
  `MenuStyles`, `HotbarStyles` and `BarTextures`.
- [Localising](Localising) - display-name keys resolve like every other label.
