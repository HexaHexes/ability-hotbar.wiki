# Config reference

> **Audience:** both

Display settings are **CLIENT** preferences: display-only, never policy,
never synced to the server, and never able to widen server rules. Ceiling
settings are **SERVER**: loaded on both sides, synced to clients, and
overridable per world via `<world>/serverconfig/`. Clients can never write
them.

Both files open in NeoForge's own configuration screen; config-editor mods
are bypassed for this mod so their editor cannot reset values you did not
edit.

## `display.*` - client display

| Key | Default | Effect |
|---|---|---|
| `display.anchor` | `aboveHotbar` | Named screen position: `aboveHotbar`, `aboveXp`, `aboveStatus`, `leftEdge` or `rightEdge`. Every value is a complete 2D placement rule, so it works with either orientation. |
| `display.statusAnchorMode` | `DYNAMIC` | Height used by `aboveStatus` only: `DYNAMIC` tracks the player's hearts, armor and oxygen; `FIXED` uses the vanilla baseline and never moves. |
| `display.horizontal` | `true` | Bar orientation: `true` = left-to-right row, `false` = top-to-bottom column. |
| `display.offsetX` | `0` | Horizontal pixel offset from the anchor, -500 to 500. |
| `display.offsetY` | `0` | Vertical pixel offset from the anchor, -500 to 500. |
| `display.scale` | `1.0` | Uniform render scale for the whole bar, 0.5 to 2.0; `1.0` is native size. |
| `display.opacity` | `1.0` | Bar opacity, 0.0 (invisible) to 1.0 (fully opaque). |
| `display.showIcons` | `true` | Draws ability icons in assigned slots (a placeholder appears when none resolves). Also governs the ability menu's row icons and slot-cell icons. |
| `display.showCooldowns` | `true` | Draws the cooldown progress overlay on slots. |
| `display.showCosts` | `true` | Draws the resource-cost indicator on slots. |
| `display.switchToast` | `true` | Shows the newly active bar's name briefly above the bar after a switch. |
| `display.slotsPerBar` | `9` | Preferred slots per bar, 1 to 18, clamped down to the server's `hotbar.maxSlots`. Bars longer than nine slots render as nine-slot segments wearing the full vanilla hotbar texture. |
| `display.hotbarCount` | `3` | Built-in hotbars in the cycle set, 1 to 10, clamped down to the server's `hotbar.maxBars`. Mod-registered bars are always included after this window and are never clipped by it. |
| `display.skipEmptyBars` | `true` | Alt+wheel cycling skips bars where every slot is unassigned (inert ids count as assigned). Direct selection (Alt+digit) never skips, and when every bar is empty the wheel still steps normally. |

## `menu.*` - client menu preferences

Search and filter state only; bar contents stay server data. A corrupt value
never blanks the menu - filters that name nothing drop to "no filter".

| Key | Default | Effect |
|---|---|---|
| `menu.descriptionScrollLines` | `16` (1–64) | Description pane lines scrolled per wheel notch. |
| `menu.dragToAssign` | `true` | Allows pressing and dragging a row's icon onto a slot cell to assign it; off = the press assigns the selected slot directly. |
| `menu.lastSubCategory` | `` (empty) | The subcategory tab the ability menu had selected when it was last closed; empty = *All*. Saved as the owning pair `tabId;filter` - it restores only with its own tab (each tab keeps its own filter while the menu is open). |
| `menu.lastTab` | `` (empty) | The menu tab last selected; empty = the All tab. An unknown or removed tab id falls back to All. |
| `menu.style` | `` (empty) | The ability menu's visual style id; empty = the shipped built-in. A stale or malformed id falls back to the built-in, never a crash. |
| `menu.barStyles` | `` (empty) | Per-bar hotbar texture styles as `barId=styleId;` pairs; empty = the vanilla default for every bar. A stale or malformed entry falls back to that bar's own textures. |

## `hotbar.*` - server ceilings

| Key | Default | Effect |
|---|---|---|
| `hotbar.maxSlots` | `10` | Highest slot count any bar may have (range 1 to 18). The client's `display.slotsPerBar` is clamped to this; clients cannot exceed it. |
| `hotbar.maxBars` | `10` | Highest number of **built-in** hotbars in the cycle set (range 1 to 10). Mod-registered bars always ride along and are never clipped, so this ceiling gates the window only. Lowering it never truncates stored bars. |

## Precedence

Effective slots = `min(display.slotsPerBar, hotbar.maxSlots)`; effective
built-in cycle window = `min(display.hotbarCount, hotbar.maxBars)`; registered
bars sit after the window unclipped either way.

## Related pages

- [Configuring the bar](Configuring-the-Bar) - the display options written
  for players, plus the keys that interact with them.
- [Ability menu](Ability-Menu) - where the `menu.*` preferences come from.
- [Styles](Styles) - what `menu.style` and `menu.barStyles` cycle through.
- [Developer guide](Developer-Guide) - how the ceilings and the cycle set are
  queried by addons.
