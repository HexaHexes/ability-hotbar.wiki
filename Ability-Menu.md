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

The layout follows the Tensura RPG System skill-menu geometry: header band,
one collapsed filter strip, the ability list in the left two thirds with
the rightmost third reserved as the detail pane, and a bottom stack of slot
cells over the hint line. Switching bars through the chip resets the target
slot and the list scroll, so a new bar always opens from the top.

## Filter strip

One collapsed row under the header:

- **Search pill** - borderless, live, case-insensitive against the displayed
  ability names. Clearing it restores the list and resets the scroll.
- **Subcategory tabs** - immediately right of the search pill: *All*, then
  one tab per `type:` subcategory that actually has entries **for the
  currently selected tab** (for example *All / Common / Extra / Intrinsic /
  Resistances / Unique* under a skills tab). Clicking a tab filters the
  list to that subcategory; clicking *All* clears it. A provider may
  register an **icon** for its subcategory chips exactly like the ability
  tabs' icons (item stack preferred, sprite fallback, none = text-only) -
  skill-book art rides the stack form. A provider adopts `type:`-prefixed
  tags to subdivide its categories; a tab whose pool has no subtypes draws
  no strip at all. A provider may also declare the strip's **order**: its
  listed tags draw first in that order, undeclared tags follow
  alphabetically, and a declared category the pool never has simply never
  draws - so a progression order like *All / Resistance / Intrinsic /
  Common / Extra / Unique / Ultimate* comes from the declaration.

The tabs are rebuilt from the same pool the rows read, after the selected
tab's membership: only subcategories with entries under the current tab
appear, so the strip can never offer a subcategory the list cannot show.
A saved subcategory that has no entries under the remembered tab drops
back to *All* when the menu opens. The chosen subcategory and the selected
tab persist across menu reopens and restarts; the bar's contents
themselves stay server data. The filter **belongs to the tab it was picked
on**: each tab remembers its own subcategory for the session, switching
tabs swaps to that tab's own choice (never a leaked one), and the saved
pair only restores with its own tab. Preference keys are in
[Config reference](Config-Reference).

## The list

The list occupies the **left two thirds** of the screen; the rightmost
third is the detail pane (below). Rows, one per ability (rows are drawn at
double the base height, 36px, so fewer fit at once - the wheel scrolls):

- the ability **icon** at double size - 32px, the whole texture squeezed
  into the one box exactly as the bar's own icons draw (suppressed when
  *Show icons* is off),
- the **name** - with the toggle state (**Enabled** / **Disabled**) under
  it for abilities that can be toggled,
- the **costs** on the right - every declared resource cost that is not
  zero, **localised** (the provider's resource name, else the prettified
  id: *50 Magicules*, never `50 tensura:magicule`) and comma-joined in
  declaration order: a right-aligned `Cost:` label on the name line, its
  value right-aligned on the bottom line at the pills' edge (a meter
  sharing that line stops 6px before the value; an all-zero or empty
  declaration draws no cost line at all),
- an **Enable / Disable** button at the row's **right end** for toggleable
  abilities (hover-highlighted like the other pills): pressing it toggles
  the ability without assigning it to a slot,
- a **mode pill** left of Enable/Disable (or at the row's right end when
  there is no toggle) for a **slotted ability that declares more than one
  mode**: it shows the slot's current mode - the first declared (the
  default) until you cycle it - and one click cycles to the next mode, so
  a mode is set from the get-go without opening anything. The cycle is the
  keybind's own server-validated request: the server resolves the slot
  **on the bar the pill belongs to** (the keybind names the active bar)
  and echoes the result; the row shows server truth. Rows lift their name
  when a toggle or mode pill is present so state and buttons share the
  bottom line.

Hovering a row adds a highlight and an accent marker down its left edge.
Assigning works two ways: **press and release a row** to assign the
selected slot (the old click), or **drag the row's icon onto a slot
cell** - the dragged icon rides the cursor, every empty cell shows the
vanilla selector as its drop mark, a filled cell under the drag shows it
too, and the release assigns that exact cell (a release anywhere else
cancels the drag). The behaviour is a client option (*Drag to assign*,
default on; with it off the press assigns directly as before). A row you
have just assigned takes the **dark shade of a selected slot cell**
(marker kept) after the pointer leaves - the click's visual confirmation,
and hovering never overrides a selection. A
cyan hairline underlines every row. Abilities the player has provably not
unlocked wear the unavailable tint and cannot be slotted; an unknown answer
neither hides nor blocks - the menu never guesses. When nothing matches, the
list says *No abilities match.* Clicking inside the detail pane's third
never assigns a row - the list ignores that region.

### Default order and filtering

Rows ship in a deterministic default order: **provider (the ability id's
namespace) -> category -> lowest tag -> id**. The order is stable across
reloads no matter how mods registered or the server synced, so a pack's
menu reads the same on every machine.

The filters compose: an ability must pass every live filter to appear -
its scope (a scoped ability shows only on its own bar), the selected tab,
the subcategory tab, and the search text. Blank text and the *All*
positions mean "no filter". Abilities a provider hides from the menu never
reach the list at all, and the subcategory tabs read the same filtered
pool as the rows, so the strip can never offer a subcategory the rows
below it cannot show.

## Detail pane

The **rightmost third** of the screen belongs to one ability: its name
with an accent underline, then the info in **labelled subsections** -
**Activation** (the declared type, plus the capitalised tags line -
subcategories read properly, *Unique*, not *type:unique*), **Stats**
(declared stats as `label: value`), **Status** (live presentation fields
with their own meters - including mastery/progress values, which live
here and only here), **Modes** (**every** available mode of a multi-mode
ability, its name plus the provider's description when it ships one under
the mode key), and **Description** (the ability's full text, wrapped).
Sections without content do not draw. The whole stack below the name
scrolls as one unit when it overflows - **16 lines per wheel notch by
default** (configurable, `menu.descriptionScrollLines`) or **press and
drag** inside the pane at four pixels of drag per line - and every line
is clipped to the pane so nothing can overflow the area. A description
stored as a translation key resolves through the provider's language
files; a key with no translation shows no line at all rather than raw key
text. (The toggle state and its Enable/Disable button live in the list
row, not the pane - see above.)

The pane is **sticky**: it follows the hovered row and keeps the last
ability when the pointer leaves the list; before the first hover it shows
what the selected slot holds (or, with nothing to show, the hint line
*Hover an ability to inspect it.*). It draws **last**, above everything
else, so nothing - not even the row names - can paint over it. An id whose
provider is gone shows in the pane as its raw id in red.

## Tabs

Above the list: a permanent **All** tab, then every tab a provider
registered, each drawn as an icon or an item stack plus its name. Clicking a
tab narrows the list alongside every other filter; the choice is remembered
and an unknown or removed tab id falls back to All. A mod whose abilities
belong only to its own hotbars registers no tabs - the strip then shows just
All and the list stays unfiltered. Tab names resolve as described in
[Localising](Localising).

Tabs are registered, never derived: the menu invents nothing from ability
ids. Two of the pack's own providers, the Iron's Spells and Pseudocore
addons, register no tabs for exactly that reason - their abilities live
only on their own bars. The Tensura provider registers three: **Skills**,
**Magic** and **Battlewill**.

A tab's identifier draws whatever produces pixels: the item stack is the
draw preference and the sprite texture its fallback; when neither produces
pixels the tab renders text-only rather than a missing-texture box.

## Bottom stack

- **Slot cells** - chamfered cells **stretched across the width**: the row
  shares everything left of the chip cluster, so nine cells plus the bar
  chip, clear pill and nav buttons reach the right edge. At most **nine
  per row** - a bar with more slots (up to 18) **splits into two aligned
  rows**. **Every cell - empty or filled - draws the vanilla hotbar
  selector as an icon-sized box** (like the world hotbar), and on a
  **filled** cell the **selector draws over the icon** - as the ISS
  hotbar already did - with the icon **filling the selector's own
  window** so it sits level and full-size inside the frame: an
  **empty** one adds the **slot number centred inside the box**, a
  **filled** one shows up to **three text lines beside the box - two
  wrapped name lines, plus the ability's mode as line three only when
  the ability declares multiple modes** (a single-mode ability keeps
  its two lines), and a cell under a **dragged ability** shows the bare
  box as the drop target (content steps aside while dragging). The name
  wraps to what remains beside the box; the mode line reads **that
  slot's own stored setting** - each slot keeps its mode, so two slots
  holding one ability can differ - and a filled slot reads as its
  ability, never its index. The **selected** cell reads darker than the
  hover lift rather than brighter. Clicking a cell makes it the target
  slot; clicking or dragging a row assigns or replaces slots.
- **Bar selector chip** beside the slot strip, right of its end and
  clamped inside the frame: shows the bar being edited (for example
  *Hotbar 1*) and cycles to the next bar on click. The chip and the
  buttons below it step through one list of bars: the built-in window
  first, then every mod-registered bar players may assign to. Bars whose
  content belongs to a mod are never listed here, and an empty bar is
  never hidden.
- **Prev/next bar buttons** rotated **vertical** beside the chip/clear
  column (prev above next, still inside the strip's band), drawn as
  style-coloured triangle glyphs (the vanilla font ships no arrow
  characters). They step through the same bar list with wrap-around and
  reset the target slot and scroll exactly like the chip. With a single
  bar they show dimmed and inert.
- **Clear slot** pill **below the bar chip** in the same column (the
  `Slot 04: <name>` readout is gone - the detail pane carries what the
  slot holds).
- **Hint line** bottom-left: *Click a slot to assign · Esc to close*.
- **Menu-style pill** bottom-right, visible once a second menu style is
  registered - see [Styles](Styles).

An assigned id whose provider is gone shows in red with its raw id
in the detail pane: kept and diagnosed, never hidden and never silently
replaced.

## Remembered preferences: an example

The menu writes its filter and style state to the client config file the
moment it closes. A `config/ability_hotbar-client.toml` after a session
with the Skills tab open, a subcategory tab chosen, the SAO Dark menu style
and one retextured bar reads:

```toml
[menu]
    #Last menu tab chosen in the ability menu (empty = the All tab)
    lastTab = "ability_tensura:skills"
    #Last subcategory filter chosen in the ability menu (empty = no filter)
    lastSubCategory = "type:unique"
    #The ability menu's style id (empty = the built-in style)
    style = "ability_hotbar:trs_saodark"
    #Per-bar hotbar styles as barId=styleId pairs separated by ';' (empty = vanilla default)
    barStyles = "ability_hotbar:bar_0=mymod:ember;"
```

The file reflects the generated defaults; the values are what the menu
wrote. Deleting the file or emptying a value returns that preference to its
default - the built-in style, the All tab, no filter. A value that names
something the game does not know (a removed style, a removed tab, a
subcategory with no entries under the remembered tab) falls back instead
of breaking the menu.

## The menu's own strings: an example

Every fixed label the menu draws comes from the mod's language file,
`assets/ability_hotbar/lang/en_us.json`. The strings a pack translation
most often overrides:

```json
"ability_hotbar.menu.title": "Ability Menu",
"ability_hotbar.menu.search": "Search abilities...",
"ability_hotbar.menu.waiting": "Waiting for bar state...",
"ability_hotbar.menu.subcategory_any": "All",
"ability_hotbar.menu.activation_fmt": "Activation: %s",
"ability_hotbar.menu.section.activation": "Activation",
"ability_hotbar.menu.section.stats": "Stats",
"ability_hotbar.menu.section.status": "Status",
"ability_hotbar.menu.section.modes": "Modes",
"ability_hotbar.menu.section.description": "Description",
"ability_hotbar.menu.detail_hint": "Hover an ability to inspect it.",
"ability_hotbar.menu.tab_all": "All",
"ability_hotbar.menu.style_default": "Style: Default",
"ability_hotbar.menu.style_fmt": "Style: %s",
"ability_hotbar.menu.menustyle_trs_saodark": "SAO Dark",
"ability_hotbar.menu.empty_slot": "(empty)",
"ability_hotbar.menu.clear": "Clear slot",
"ability_hotbar.menu.no_results": "No abilities match.",
"ability_hotbar.menu.hint": "Click a slot to assign \u00b7 Esc to close",
"ability_hotbar.menu.toggle_on": "Enabled",
"ability_hotbar.menu.toggle_off": "Disabled",
"ability_hotbar.menu.toggle_enable": "Enable",
"ability_hotbar.menu.toggle_disable": "Disable",
```

Source: ability-hotbar, `src/main/resources/assets/ability_hotbar/lang/en_us.json`

How the vocabulary labels resolve, with and without a provider's
translations, is the subject of [Localising](Localising).

## Related pages

- [Configuring the bar](Configuring-the-Bar) - display settings the menu and
  bar honour, including icons.
- [Styles](Styles) - the two style pills and what they cycle.
- [Config reference](Config-Reference) - the remembered filter and tab keys.
- [Localising](Localising) - how names, categories, tags and tabs get their
  text.
- [API surface](Api-Surface) - the developer view of the same features:
  tabs, scopes, the query layer and the style registries.
