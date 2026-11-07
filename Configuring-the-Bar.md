# Configuring the bar

> **Audience:** modpack maker

The bar's look is a **CLIENT** setting: display-only, never a rule. It opens
in NeoForge's own configuration screen, is never sent to the server, and can
never widen what the server allows. Menu filters and style choices are
remembered the same client-side way (see [Config reference](Config-Reference)).

Two settings are clamped by the server: the slot count and the number of
built-in hotbars in the cycle. A pack owner sets those ceilings per world in
`<world>/serverconfig/`, and a player's preference can only go down to meet
them.

## Where the bar sits

| Setting | Default | Effect |
|---|---|---|
| `display.anchor` | `aboveHotbar` | Named screen position: `aboveHotbar`, `aboveXp`, `aboveStatus`, `leftEdge` or `rightEdge`. Each is a full 2D placement rule, so every value works with either orientation. |
| `display.statusAnchorMode` | `DYNAMIC` | Only read for `aboveStatus`: `DYNAMIC` tracks the player's hearts, armor and oxygen; `FIXED` uses the vanilla baseline and never moves. |
| `display.offsetX` / `display.offsetY` | `0` | Pixel offset from the anchor, each from -500 to 500. |
| `display.scale` | `1.0` | Uniform render scale for the whole bar, 0.5 to 2.0; `1.0` is native size. |
| `display.opacity` | `1.0` | Transparency of the whole bar, 0.0 (invisible) to 1.0 (fully opaque). |

## Orientation and cycle

| Setting | Default | Effect |
|---|---|---|
| `display.horizontal` | `true` | `true` draws a left-to-right row, `false` a top-to-bottom column. |
| `display.slotsPerBar` | `9` | Preferred slots per bar, 1 to 18, clamped to the server's `hotbar.maxSlots`. Bars longer than nine slots render as nine-slot segments, each wearing the full vanilla hotbar texture. |
| `display.hotbarCount` | `3` | How many **built-in** hotbars Alt+wheel and Alt+number cycle through, 1 to 10, clamped to the server's `hotbar.maxBars`. Mod-registered hotbars are always included after this window and are never clipped by it. |
| `display.skipEmptyBars` | `true` | Alt+wheel steps over bars whose slots are all unassigned. Direct selection (Alt+number) always lands where pressed, and when every bar is empty the wheel still steps normally. |

## What the slots show

| Setting | Default | Effect |
|---|---|---|
| `display.showIcons` | `true` | Draws ability icons in assigned slots, with a placeholder when none resolves. The same switch governs the ability menu's row icons and slot-cell icons; without it those stay number-only. |
| `display.showCooldowns` | `true` | Draws the cooldown progress overlay on slots. |
| `display.showCosts` | `true` | Draws the resource-cost indicator on slots. |
| `display.switchToast` | `true` | After switching bars, the new bar's name appears briefly above the bar. |

## Keys that interact with these settings

- **Ctrl + wheel** moves the selected-slot cursor; the plain wheel still
  drives the vanilla hotbar.
- **Alt + wheel** switches bars prev/next, honouring *Skip empty hotbars*;
  Ctrl+wheel wins when both are held.
- **Ctrl + 1..9** activates a slot directly and moves the cursor to it.
- **Alt + 1..9 / Alt + 0** selects a bar directly and never skips.
- **G** activates the selected slot; **grave** opens the ability menu.

All of them are rebindable in vanilla's Controls screen under **Ability
Hotbar**, and none of them steal plain wheel, number-key or chat input.

## Related pages

- [Config reference](Config-Reference) - every option from both config files
  in one table, including the remembered menu preferences and the server
  ceilings.
- [Ability menu](Ability-Menu) - the menu these preferences feed.
- [Styles](Styles) - the two style choices the menu remembers.
