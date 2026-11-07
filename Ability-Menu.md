# Ability menu

> **Audience:** modpack maker

The menu opens on the **grave accent** key (left of 1, rebindable) and closes
on the same key again or Esc. The world does not pause while it is open.
Every change is a request the server checks: what appears after a click is
the server's answer, not the click.

## Header band

- **Title** top-left, with a thin accent underline.
- **Bar selector chip** top-right: shows the bar being edited (for example
  *Hotbar 1*) and cycles to the next bar on click. The chip and the
  prev/next buttons step through one list of bars: the built-in window
  first, then every mod-registered bar players may assign to. Bars whose
  content belongs to a mod are never listed here, and an empty bar is never
  hidden.
- **Used/total** readout next to the chip (for example `4/9`).
- **Slot meter** under it: a small fill bar for how full the bar is.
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
  to that subcategory; clicking *All* clears it. A provider adopts `type:`-prefixed tags to subdivide its categories; a tab whose pool has no
  subtypes draws no strip at all.

The chosen subcategory and the selected tab persist across menu reopens
and restarts; the bar's contents themselves stay server data. Preference
keys are in [Config reference](Config-Reference).

## The list

Full-width rows, one per ability (rows are drawn at double the base
height, so fewer fit at once - the wheel scrolls):

- the ability **icon** at double size (suppressed when *Show icons* is off),
- the **name**,
- the **cost** on the right - the ability's first declared resource cost.

Hovering a row adds a highlight and an accent marker down its left edge. A
cyan hairline underlines every row. Abilities the player has provably not
unlocked wear the unavailable tint and cannot be slotted; an unknown answer
neither hides nor blocks - the menu never guesses. When nothing matches, the
list says *No abilities match.*

## Inline hover metadata

Hovering a row opens a panel **directly under that row** (flipped above for
the last row) - no detail pane, no sidebar. The panel draws **last**, above
the list and its chrome, so nothing can paint over it. Lines appear in this
order: category, tags and cost; declared stats as `label: value`; live
presentation fields, some with their own meter - including mastery/progress
values, which live here and only here (the rows carry no inline value
strip); a toggle line with an Enable/Disable button when the ability
toggles; then the first line of the description.

## Tabs

Above the list: a permanent **All** tab, then every tab a provider
registered, each drawn as an icon or an item stack plus its name. Clicking a
tab narrows the list alongside every other filter; the choice is remembered
and an unknown or removed tab id falls back to All. A mod whose abilities
belong only to its own hotbars registers no tabs - the strip then shows just
All and the list stays unfiltered. Tab names resolve as described in
[Localising](Localising).

## Bottom stack

- **Slot detail line** - `Slot 04: <name>` (or *(empty)*), with the
  **Clear slot** pill at the right end.
- **Slot cells** - one chamfered cell per slot (double height, with a
  double-size icon before its number when the cell is wide enough and icons
  are on), numbered `01` upwards; otherwise it stays a
  number-only cell. Clicking a cell makes it the target slot; clicking a row
  assigns or replaces that slot.
- **Hint line** bottom-left: *Click a slot to assign · Esc to close*.
- **Prev/next bar buttons** (`◀` `▶`) at the right end of the hint line,
  drawn as style-coloured triangle glyphs. They step through the same bar
  list with wrap-around and reset the target slot and scroll exactly like
  the header chip. With a single bar they show dimmed and inert.
- **Menu-style pill** immediately right of those buttons, visible once a
  second menu style is registered - see [Styles](Styles).

An assigned id whose provider is gone shows in red with its raw id: kept and
diagnosed, never hidden and never silently replaced.

## Related pages

- [Configuring the bar](Configuring-the-Bar) - display settings the menu and
  bar honour, including icons.
- [Styles](Styles) - the two style pills and what they cycle.
- [Config reference](Config-Reference) - the remembered filter and tab keys.
- [Localising](Localising) - how names, categories, tags and tabs get their
  text.
