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

## The two config files

The client settings live in `config/ability_hotbar-client.toml`, the server
ceilings in `config/ability_hotbar-server.toml` (overridable per world in
`<world>/serverconfig/`). Both open in NeoForge's own configuration screen.

The server file is short; with the shipped defaults the mod generates:

```toml
[hotbar]
	#Maximum slots per hotbar bar (server ceiling - clients cannot exceed this)
	# Default: 10
	# Range: 1 ~ 18
	maxSlots = 10
	#Maximum built-in hotbars in the cycle set (server ceiling; mod-registered bars always ride along and are never clipped)
	# Default: 10
	# Range: 1 ~ 10
	maxBars = 10
```

The client file carries the display group, plus the menu's remembered
`menu.*` preferences in their own group (an example is on
[Ability menu](Ability-Menu)). The display group's generated shape, with
the shipped defaults:

```toml
[display]
	#Bar anchor: aboveHotbar, aboveXp, aboveStatus, leftEdge or rightEdge (valid with either orientation)
	#Allowed Values: ABOVE_HOTBAR, ABOVE_XP, ABOVE_STATUS, LEFT_EDGE, RIGHT_EDGE
	anchor = "ABOVE_HOTBAR"
	#Bar orientation: true = horizontal, false = vertical
	horizontal = true
	#Preferred slots per hotbar bar (clamped to the server's maxSlots)
	# Default: 9
	# Range: 1 ~ 18
	slotsPerBar = 9
	#Built-in hotbars in the cycle set (clamped to the server's maxBars; mod-registered bars are always included)
	# Default: 3
	# Range: 1 ~ 10
	hotbarCount = 3
	#Mouse-wheel bar cycling skips bars with no assigned abilities (direct selection always lands where pressed)
	skipEmptyBars = true
	#Show the bar's name briefly after switching hotbars
	switchToast = true
	#Bar opacity (0.0 to 1.0)
	# Default: 1.0
	# Range: 0.0 ~ 1.0
	opacity = 1.0
	#Show cooldown progress on slots
	showCooldowns = true
	#Horizontal offset (pixels) from the bar's anchor
	# Default: 0
	# Range: -500 ~ 500
	offsetX = 0
	#Vertical offset (pixels) from the bar's anchor
	# Default: 0
	# Range: -500 ~ 500
	offsetY = 0
	#Bar render scale (0.5 to 2.0)
	# Default: 1.0
	# Range: 0.5 ~ 2.0
	scale = 1.0
	#Draw ability icons in assigned slots
	showIcons = true
	#aboveStatus height: DYNAMIC tracks the player's hearts, armor and oxygen; FIXED uses the vanilla baseline (only read when display.anchor = aboveStatus)
	#Allowed Values: FIXED, DYNAMIC
	statusAnchorMode = "DYNAMIC"
```

The file reflects the generated defaults; the comments are the ones the
configuration screen shows.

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
| `display.switchToast` | `true` | After switching bars, the new bar's name appears briefly above the bar. |
| `display.switchToastDurationMs` | `2500` | How long that toast stays, in milliseconds (0–10000); `0` keeps it from ever showing. |
| `display.switchToastOffsetY` | `12` | Pixels above the bar the toast sits (0–48). |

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
That last rule is deliberate: a modifier-gated control must never intercept
the plain wheel or the vanilla hotbar keys, so a player who never installs
a second keybind notices nothing.

## Worked examples

A vertical bar down the left edge, scaled down a little, that skips nothing:

```toml
[display]
	anchor = "leftEdge"
	horizontal = false
	scale = 0.75
	opacity = 0.9
	slotsPerBar = 6
	hotbarCount = 2
	skipEmptyBars = false
```

Every anchor value works with either orientation, so `leftEdge` plus
`horizontal = false` is a complete placement - no pixel math needed. The
same block with `anchor = "rightEdge"` mirrors it to the other side.

A server ceiling for a pack that wants shorter bars and a two-bar built-in
cycle, in `<world>/serverconfig/ability_hotbar-server.toml`:

```toml
[hotbar]
	maxSlots = 6
	maxBars = 2
```

A client that had `slotsPerBar = 9` clamps down to 6 on the next sync;
`hotbarCount = 3` clamps to 2. Direct selection (Alt+number) and
mod-registered bars are unaffected: registered bars ride after the window
and are never clipped by `maxBars`, and lowering a ceiling never truncates
a player's stored bars.

## Related pages

- [Config reference](Config-Reference) - every option from both config files
  in one table, including the remembered menu preferences and the server
  ceilings.
- [Ability menu](Ability-Menu) - the menu these preferences feed.
- [Styles](Styles) - the two style choices the menu remembers.
- [API surface](Api-Surface) - how an addon reads the cycle window and the
  ceilings through the registration APIs.
