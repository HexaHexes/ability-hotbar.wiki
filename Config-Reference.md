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

File: `config/ability_hotbar-client.toml`, group `[display]`.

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
| `display.switchToast` | `true` | Shows the newly active bar's name briefly above the bar after a switch. |
| `display.switchToastDurationMs` | `2500` (0–10000) | How long the switch toast stays on screen, in milliseconds; `0` keeps it from ever showing. |
| `display.switchToastOffsetY` | `12` (0–48) | Pixels above the bar the switch toast sits. |
| `display.slotsPerBar` | `9` | Preferred slots per bar, 1 to 18, clamped down to the server's `hotbar.maxSlots`. Bars longer than nine slots render as nine-slot segments wearing the full vanilla hotbar texture. |
| `display.hotbarCount` | `3` | Built-in hotbars in the cycle set, 1 to 10, clamped down to the server's `hotbar.maxBars`. Mod-registered bars are always included after this window and are never clipped by it. |
| `display.skipEmptyBars` | `true` | Alt+wheel cycling skips bars where every slot is unassigned (inert ids count as assigned). Direct selection (Alt+digit) never skips, and when every bar is empty the wheel still steps normally. |

## `menu.*` - client menu preferences

File: `config/ability_hotbar-client.toml`, group `[menu]`. Written by the
ability menu itself when it closes.

Search and filter state only; bar contents stay server data. The menu
remembers the selected tab and the subcategory tab, nothing else. A corrupt
value never blanks the menu - filters that name nothing drop to "no filter".

| Key | Default | Effect |
|---|---|---|
| `menu.lastTab` | `` (empty) | The menu tab last selected; empty = the All tab. An unknown or removed tab id falls back to All. |
| `menu.descriptionScrollLines` | `16` (1–64) | Description pane lines scrolled per wheel notch. |
| `menu.dragToAssign` | `true` | Allows pressing and dragging a row's icon onto a slot cell to assign it; off = the press assigns the selected slot directly. |
| `menu.lastSubCategory` | `` (empty) | The subcategory tab the ability menu had selected when it was last closed; empty = *All*. Saved as the owning pair `tabId;filter` - it restores only with its own tab (each tab keeps its own filter while the menu is open). A saved value with no entries under the remembered tab drops back to no filter when the menu opens. |
| `menu.style` | `` (empty) | The ability menu's visual style id; empty = the shipped built-in. A stale or malformed id falls back to the built-in, never a crash. |
| `menu.barStyles` | `` (empty) | Per-bar hotbar texture styles as `barId=styleId;` pairs; empty = the vanilla default for every bar. A stale or malformed entry falls back to that bar's own textures. |
| `menu.listScrollRows` | `1` (1–8) | Ability list rows scrolled per wheel notch. |
| `menu.pauseGame` | `false` | Whether opening the ability menu pauses the game in singleplayer. |
| `menu.detailPaneWidthPercent` | `33` (25–60) | Detail pane width as a percent of the screen; the list takes the rest. |
| `menu.selectionAlpha` | `88` (0–255) | Alpha of the selected row and slot-cell highlight (the darker shade, per the menu's brief). |
| `menu.hoverAlpha` | `55` (0–255) | Alpha of the hovered row and slot-cell highlight. |
| `menu.dragThresholdPx` | `6` (1–32) | Pixels a row must move before a press becomes a drag onto a slot cell. |
| `menu.detailDragPixelsPerLine` | `4` (1–20) | Pixels of press-dragging inside the detail pane per line scrolled. |
| `menu.rowHeight` | `36` (24–64) | Height of each ability list row in pixels; the row's own layout (name, state line, buttons) derives from it. |
| `menu.slotCellHeight` | `32` (30–48) | Height of the bottom slot cells in pixels. The floor is 30 because the three-line cell (two name lines plus the mode line) needs it; the selector box and the strip derive from it. |

## `hotbar.*` - server ceilings

File: `config/ability_hotbar-server.toml`, group `[hotbar]`; per-world
override in `<world>/serverconfig/ability_hotbar-server.toml`.

| Key | Default | Effect |
|---|---|---|
| `hotbar.maxSlots` | `10` | Highest slot count any bar may have (range 1 to 18). The client's `display.slotsPerBar` is clamped to this; clients cannot exceed it. |
| `hotbar.maxBars` | `10` | Highest number of **built-in** hotbars in the cycle set (range 1 to 10). Mod-registered bars always ride along and are never clipped, so this ceiling gates the window only. Lowering it never truncates stored bars. |
| `hotbar.maxPresetNameLength` | `32` (8–64) | Highest number of characters in a saved loadout preset's name; longer names are refused at the payload boundary, on both sides (clients read the synced value). |

## Precedence

Effective slots = `min(display.slotsPerBar, hotbar.maxSlots)`; effective
built-in cycle window = `min(display.hotbarCount, hotbar.maxBars)`; registered
bars sit after the window unclipped either way.

Example - a pack sets `hotbar.maxSlots = 6` and `hotbar.maxBars = 2` in its
world's serverconfig, while a player has `slotsPerBar = 9`, `hotbarCount =
3` and four mod-registered bars installed. The effective values: 6 slots
per bar, 2 built-in bars in the Alt+wheel window, then the four registered
bars in registration order - the ceiling never touches them. Alt+wheel
walks all six bars; Alt+1 and Alt+2 reach the built-ins.

Example - the `menu.barStyles` encoding, one entry per styled bar:

```
ability_hotbar:bar_0=mymod:ember;mymod:extra=mymod:ember
```

Two pairs, separated by `;`; each pair is `barId=styleId`. A pair whose
style id names nothing registered is skipped for that bar and the other
entries still apply. The encoding is unambiguous because a
resource-location path can never contain `;` or `=`.

## Related pages

- [Configuring the bar](Configuring-the-Bar) - the display options written
  for players, plus the keys that interact with them.
- [Ability menu](Ability-Menu) - where the `menu.*` preferences come from.
- [Styles](Styles) - what `menu.style` and `menu.barStyles` cycle through.
- [Developer guide](Developer-Guide) - how the ceilings and the cycle set are
  queried by addons.
- [API surface](Api-Surface) - the registries behind `menu.style`,
  `menu.barStyles` and the cycle window.
