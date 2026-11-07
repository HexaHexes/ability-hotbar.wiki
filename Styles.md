# Styles

> **Audience:** both

There are two independent style systems: how the **ability menu** looks, and which **sprites the bar** wears. Players change both from the menu; mods register new ones at setup.

## For players

### Menu style

The menu's palette and backdrop are one named skin. The **style pill** sits at the right end of the hint line at the bottom of the menu; it appears once a second style is registered (with only the built-in there is nothing to cycle). Clicking it steps through every registered style and back to the built-in, and the current name shows on the pill - *SAO Dark* for the shipped one.

The choice is remembered as a client preference (`menu.style`). An empty value means the built-in; a value that names nothing the game knows falls back to the built-in instead of breaking the menu.

The shipped built-in is a palette sync of Tensura RPG System's default SAO Dark theme: dark blue background and panels, pale text, cyan accent, orange action colour, a light dim on the world behind the screen and a glassy panel opacity. Everything the menu draws - fills, hairlines, meters, text - comes from that one skin, so a registered style replaces the whole look.

### Bar texture style

A **style pill** also sits on the header's second line, right side, when the selected bar is one players may assign to and at least one style is registered. It shows the bar's current texture set - *Style: Default* is the vanilla hotbar pair - and clicking cycles: default, then each registered style, then back to default.

The choice is remembered **per bar** as a client preference (`menu.barStyles`, a `barId=styleId;...` list). A bar whose content belongs to a mod keeps that mod's look and shows no cycler; a stale or malformed entry simply falls back to the bar's own textures. Default means the vanilla background and selection sprites.

See [Config reference](Config-Reference) for both preference keys and [Ability menu](Ability-Menu) for where the pills sit.

---

## For developers

### Menu styles

A menu style is palette and rendering parameters as data, so the screen draws through one resolved style instead of one-off colours.

```java
public record MenuStyle(int background, int raised, int text, int muted, int accent,
        int action, int dimPercent, int opacityPercent)

public static final MenuStyle TRS_SAODARK
public static final MenuStyle DEFAULT = TRS_SAODARK

public static int alpha(int rgb, int percent)
public int glass(int color)
```

`alpha` bakes a percentage into the alpha byte over the low 24 bits (the synced theme's own formula); `glass` is a colour at the style's panel opacity. `TRS_SAODARK` is the Tensura RPG System `SAO_DARK` palette (their enum, MIT, recorded with provenance): background `0x131D2C`, raised `0x22354A`, text `0xEAF4FF`, muted `0x95ACC2`, accent `0x67DDED`, action `0xFFC679`, dim `15%`, opacity `78%`. Re-syncing their palette later is a deliberate edit, never an automatic coupling.

```java
public static void register(ResourceLocation id, String displayNameKey, MenuStyle style)
public static Optional<MenuStyleEntry> get(ResourceLocation id)
public static List<MenuStyleEntry> all()
public static MenuStyle active(String configuredId)
public record MenuStyleEntry(ResourceLocation id, String displayNameKey, MenuStyle style)
```

Rules: call `register` at mod setup; a null id or style and a blank display name key throw `IllegalArgumentException`, a duplicate id throws `IllegalStateException` (loud ownership, same contract as bars and tabs). Registration order is the cycler's order. The shipped default is pre-registered core-owned as `ability_hotbar:trs_saodark` with the display name key `ability_hotbar.menu.menustyle_trs_saodark`. The screen resolves the client preference `menu.style` through `active`: a known id resolves, an unknown or malformed value falls back to the built-in, never a crash.

### Bar texture styles

A hotbar style names a texture set for reuse and presentation.

```java
public record HotbarStyle(ResourceLocation id, String displayNameKey, BarTextures textures)

public record BarTextures(@Nullable ResourceLocation background,
        @Nullable ResourceLocation selection)
public static final BarTextures DEFAULT = new BarTextures(null, null)

public ResourceLocation backgroundOr(ResourceLocation fallback)
public ResourceLocation selectionOr(ResourceLocation fallback)

public static void register(ResourceLocation id, String displayNameKey, BarTextures textures)
public static Optional<HotbarStyle> get(ResourceLocation id)
public static Optional<BarTextures> textures(ResourceLocation id)
public static List<HotbarStyle> all()
public static BarTextures effective(HotbarRegistration registration, String rawStyles,
        ResourceLocation barId)
public static String playerStyleId(String rawStyles, ResourceLocation barId)
public static String withStyle(String rawStyles, ResourceLocation barId, @Nullable String styleId)
```

`register` is setup-time and loud: null ids, blank keys or null textures throw `IllegalArgumentException`, a duplicate id throws `IllegalStateException`. Register styles **before** the bars that use them - a content bar naming an unknown style fails loudly with both ids at registration.

`effective` holds the whole resolution policy: a player's choice from the `menu.barStyles` preference applies to **assignable bars only** (a content bar keeps its mod's brand) and only when the style still exists; anything else returns the registration's textures, which default to vanilla. A stale or unparseable entry logs a debug line and falls back - never a crash. `playerStyleId` and `withStyle` parse and rewrite the preference string (`barId=styleId;...` pairs, separated by `;`, safe because resource-location paths never contain `;` or `=`).

Sprite ids and the GUI-atlas recipe: [Content bars](Content-Bars). Or register a texture set directly with `BarTextures`.

## Related pages

- [Content bars](Content-Bars) - picking a style at content-bar registration.
- [Developer guide](Developer-Guide) - the registration APIs these signatures belong to.
- [Localising](Localising) - display-name keys resolve like every other label.
