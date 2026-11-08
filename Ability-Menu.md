# Ability menu

> **Audience:** modpack maker

The menu opens on the **grave accent** key (left of 1, rebindable) and closes
on the same key again or Esc. The world does not pause while it is open.
Every change is a request the server checks: what appears after a click is
the server's answer, not the click.

## Header band

- **Title** top-left, with a thin accent underline.
- **Slot meter** top-right: a small fill bar for how full the bar is. (The
  used/total readout is gone, and the bar selector chip moved to the
  bottom stack - see below.)
- On the header's second line: the **tab strip** on the left and, when
  styles exist for the selected bar, the **style pill** on the right (see
  [Styles](Styles)).

## Filter strip

One collapsed row under the header:

- **Search pill** - borderless, live, case-insensitive against the displayed
  ability names. Clearing it restores the list and resets the scroll.
- **Subcategory tabs** - immediately right of the search pill: *All*, then
  one tab per `type:` subcategory that actually has entries **for the
  currently selected tab** (for example *All / Common / Extra / Intrinsic /
  Resistances / Unique* under a skills tab). Clicking a tab filters the list
  to that subcategory; clicking *All* clears it. A provider may register an
  **icon** for its subcategory chips exactly like the ability tabs' icons
  (item stack preferred, sprite fallback, none = text-only) - skill-book
  art rides the stack form. A provider adopts `type:`-prefixed tags to subdivide its categories; a tab whose pool has no
  subtypes draws no strip at all. A provider may also declare the strip's
  **order**: its listed tags draw first in that order, undeclared tags
  follow alphabetically, and a declared category the pool never has simply
  never draws - so a progression order like *All / Resistance / Intrinsic /
  Common / Extra / Unique / Ultimate* comes from the declaration.

The chosen subcategory and the selected tab persist across menu reopens
and restarts; the bar's contents themselves stay server data. The filter
**belongs to the tab it was picked on**: each tab remembers its own
subcategory for the session, switching tabs swaps to that tab's own
choice (never a leaked one), and the saved pair only restores with its
own tab. Preference keys are in [Config reference](Config-Reference).

## The list

The list occupies the **left two thirds** of the screen; the rightmost
third is the detail pane (below). Rows, one per ability (drawn at double
the base height, so fewer fit at once - the wheel scrolls):

- the ability **icon** at double size (suppressed when *Show icons* is off),
- the **name** - with the toggle state (**Enabled** / **Disabled**) under it
  for abilities that can be toggled,
- the **cost** on the right - the ability's first declared resource cost,
  **localised** (the provider's resource name, else the prettified id:
  *50 Magicules*, never `50 tensura:magicule`), on the name line (the
  pills below own the bottom line),
- an **Enable / Disable** button at the row's **right end** for toggleable
  abilities (hover-highlighted like the other pills): pressing it toggles
  the ability without assigning it to a slot,
- a **mode pill** left of Enable/Disable (or at the row's right end when
  there is no toggle) for a **slotted ability that declares more than one
  mode**: it shows the slot's current mode - the first declared (the
  default) until you cycle it - and one click cycles to the next mode, so a
  mode is set from the get-go without opening anything. The cycle is the
  keybind's own server-validated request: the server resolves the slot
  **on the bar the pill belongs to** (the keybind names the active bar)
  and echoes the result; the row shows server truth. Rows lift their name when
  a toggle or mode pill is present so state and buttons share the bottom
  line.

Hovering a row adds a highlight and an accent marker down its left edge.
Assigning works two ways: **press and release a row** to assign the
selected slot (the old click), or **drag the row's icon onto a slot
cell** - the dragged icon rides the cursor, every empty cell shows the
vanilla selector as its drop mark, a filled cell under the drag shows it
too, and the release assigns that exact cell (a release anywhere else
cancels the drag). The behaviour is a client option (*Drag to assign*,
default on; with it off the press assigns directly as before). A row
you have just assigned takes the **dark shade of a
selected slot cell** (marker kept) after the pointer leaves - the click's
visual confirmation, and hovering never overrides a selection. A
cyan hairline underlines every row. Abilities the player has provably not
unlocked wear the unavailable tint and cannot be slotted; an unknown answer
neither hides nor blocks - the menu never guesses. When nothing matches, the
list says *No abilities match.*

## Detail pane

The **rightmost third** of the screen belongs to one ability: its name
with an accent underline, then the info in **labelled subsections** -
**Activation** (the declared type, plus the capitalised tags line -
subcategories read properly, *Unique*, not *type:unique*), **Costs**
(**every** declared cost as *amount + localised resource name*), **Stats**
(declared stats as `label: value`), **Status** (live presentation
fields with their own meters - including mastery/progress values, which
live here and only here), **Modes** (**every** available mode of a
multi-mode ability, its name plus the provider's description when it
ships one under the mode key), and **Description** (the ability's full
text, wrapped). Sections without content do not draw. The whole stack
below the name scrolls as one unit when it overflows - **16 lines per
wheel notch by default** (configurable, `menu.descriptionScrollLines`)
or **press and drag** inside the pane at four pixels of drag per line -
and every line is clipped to the pane so nothing can overflow the area.
A description stored as a
translation key resolves through the provider's language files; a key
with no translation shows no line at all rather than raw key text. (The
toggle state and its Enable/Disable button live in the list row, not the
pane - see above.)

The pane is **sticky**: it follows the hovered row and keeps the last
ability when the pointer leaves the list; before the first hover it shows
what the selected slot holds (or a hint line). It draws **last**, above
everything else, so nothing - not even the row names - can paint over it.
An id whose provider is gone shows in the pane as its raw id in red.

## Tabs

Above the list: a permanent **All** tab, then every tab a provider
registered, each drawn as an icon or an item stack plus its name. Clicking a
tab narrows the list alongside every other filter; the choice is remembered
and an unknown or removed tab id falls back to All. A mod whose abilities
belong only to its own hotbars registers no tabs - the strip then shows just
All and the list stays unfiltered. Tab names resolve as described in
[Localising](Localising).

## Bottom stack

- **Slot cells** - chamfered cells **stretched across the width**: the row
  shares everything left of the chip cluster, so nine cells plus the bar
  chip, clear pill and nav buttons reach the right edge. At most **nine
  per row** - a bar with more slots (up to 18) **splits into two aligned
  rows**. **Every cell - empty or filled - draws the vanilla hotbar
  selector as an icon-sized box** (like the world hotbar): an **empty**
  one adds the **slot number centred inside the box**, a **filled** one
  holds **only its icon - resized to fit the box** - with the **name and
  mode beside it**, and a cell under a **dragged ability** shows the bare
  box as the drop target (content steps aside while dragging). The name
  is truncated to what remains beside the box, and the ability's
  **current mode** (when it declares modes) sits under it - filled from
  the provider's live projection, so the cell reads exactly what an
  activation would use; a filled slot reads as its
  ability, never its index. The
  **selected** cell reads
  darker than the hover lift rather than brighter. Clicking a cell makes
  it the target slot; clicking or dragging a row assigns or replaces
  slots.
- **Bar selector chip** beside the slot strip: shows the bar being edited
  (for example *Hotbar 1*) and cycles to the next bar on click. The chip
  and the buttons below it step through one list of bars: the built-in
  window first, then every mod-registered bar players may assign to. Bars
  whose content belongs to a mod are never listed here, and an empty bar
  is never hidden.
- **Prev/next bar buttons** rotated **vertical** beside the chip/clear
  column (prev above next, still inside the strip's band), drawn as
  style-coloured triangle glyphs (the vanilla font ships
  no arrow characters). They step through the same bar list with
  wrap-around and reset the target slot and scroll exactly like the chip.
  With a single bar they show dimmed and inert.
- **Clear slot** pill **below the bar chip** in the same column (the
  `Slot 04: <name>` readout is gone - the detail pane carries what the
  slot holds).
- **Hint line** bottom-left: *Click a slot to assign - Esc to close*.
- **Menu-style pill** bottom-right, visible once a second menu style is
  registered - see [Styles](Styles).

An assigned id whose provider is gone shows in red with its raw id in the
detail pane: kept and diagnosed, never hidden and never silently replaced.
## Related pages

- [Configuring the bar](Configuring-the-Bar) - display settings the menu and
  bar honour, including icons.
- [Styles](Styles) - the two style pills and what they cycle.
- [Config reference](Config-Reference) - the remembered filter and tab keys.
- [Localising](Localising) - how names, categories, tags and tabs get their
  text.
