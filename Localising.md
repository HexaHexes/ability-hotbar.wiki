# Localising

> **Audience:** modpack maker

The menu never shows a raw category id, tag or provider namespace. Every open
vocabulary first checks a convention translation key, and when no translation
exists it falls back to a prettified version of the raw value. Translations
live in the normal place: `assets/<namespace>/lang/en_us.json` (and the other
language files) of whichever mod owns the text.

## The fallback rule

Prettified means: separators become spaces, the first letter is capitalised.
Separators are `/`, `:` and `_`.

| Raw value | Reads as |
|---|---|
| `tensura:magic` | `Magic` |
| `battlewill_style` | `Battlewill style` |
| `type:unique` (subcategory) | `Unique` |

So a missing translation never produces a raw id or a missing-key message on
screen - it produces readable text. A provider that wants exact wording ships
the convention key; without it the prettified text shows.

## Convention keys

| What | Key | Notes |
|---|---|---|
| Category | `ability_hotbar.category.<namespace>.<path>` | Path separators become dots, so category `tensura:magic` looks for `ability_hotbar.category.tensura.magic`. |
| Tag | `ability_hotbar.tag.<tag>` | Separators become dots, underscores kept: tag `battlewill_style` looks for `ability_hotbar.tag.battlewill_style`. |
| Subcategory | the tag key again | `type:unique` looks for `ability_hotbar.tag.type.unique`. One provider translation covers both the tag text (the detail pane's tags line) and the subcategory tab. |
| Provider (mod) | `ability_hotbar.provider.<namespace>` | The convention stays; no menu surface shows it today (the provider filter chip was removed). |
| Stat label | the provider's own key | Stat keys are provider-owned, like an ability's display name. Untranslated, the key's last segment is prettified: `mymod.stats.cooldown` reads as `Cooldown`. |
| Tab name | the provider's own key | Registered menu tabs behave the same way: untranslated, the last segment of the key is prettified. The tab text never renders as a raw key. |
| Bar name | the bar owner's key | Built-in bars use `ability_hotbar.bar_0` .. `ability_hotbar.bar_9` (*Hotbar 1* .. *Hotbar 10*). A registered bar shows the key its owner declared; an id nobody knows shows the raw id as a diagnostic, never an invented name. |

Subcategories have one extra fallback step: when the tag key is absent, the
`type:` prefix is stripped and the remainder prettified, so `type:unique`
still reads *Unique* with no translation shipped at all.

## Examples: provider language files

The Tensura provider ships its tab names and its one presentation-field
label under its own namespace - the whole file is four lines:

```json
{
  "ability_tensura.menu.field.mastery": "Mastery",
  "ability_tensura.tab.skills": "Skills",
  "ability_tensura.tab.magic": "Magic",
  "ability_tensura.tab.battlewill": "Battlewill"
}
```

Source: ability-tensura, `src/main/resources/assets/ability_tensura/lang/en_us.json`

With this file present, the tab strip reads *All | Skills | Magic |
Battlewill* and the detail pane's progress meter is labelled *Mastery*.
Delete the file and the tabs still read *Skills*, *Magic* and *Battlewill*
- the prettified last segments - and the meter label reads *Mastery* too;
the convention means nothing breaks, the wording is just no longer curated.

A registered bar's name rides the same rule. The Pseudocore addon names its
bar with this key, shown next to the switch toast and wherever the bar is
listed:

```json
"pseudocore_curios.bar.curios": "Pseudocore Cores"
```

Source: pseudocore-curios, `src/main/resources/assets/pseudocore_curios/lang/en_us.json`

A pack translation can override it by shipping the same key in the pack's
own language file; the bar's owner keeps the default.

## How a provider supplies text

- Each ability carries its own display-name key; the menu renders that
  translation directly, so an ability's name is the owning mod's to write.
- Ability descriptions, stat values and presentation fields come from the
  ability's provider in the same way; the menu only applies the label
  resolution above.
- Category, tag, subcategory, provider, stat and tab texts are the provider's
  to translate under the convention keys, and optional: the prettified
  fallback shows readable text without them.

## The mod's own strings

Ability Hotbar ships its labels in `assets/ability_hotbar/lang/en_us.json`.
The groups you may want to override in a pack translation:

| Key group | Holds |
|---|---|
| `ability_hotbar.menu.*` | Menu title, search hint, the *All* labels (the tab strip and the subcategory tabs), *Clear slot*, the hint line, *No abilities match.*, style names, toggle labels |
| `ability_hotbar.configuration.*` | Configuration screen names and tooltips |
| `ability_hotbar.anchor.*`, `ability_hotbar.status_anchor_mode.*` | Position and status-height option names |
| `ability_hotbar.bar_0` .. `ability_hotbar.bar_9` | Built-in bar names |
| `key.categories.abilityhotbar`, `key.abilityhotbar.*` | Controls-screen category and key names |

Translations for other languages live in their own files.

A slice of the shipped file - the bar names and the *All* labels a pack
most often rewords:

```json
"ability_hotbar.bar_0": "Hotbar 1",
"ability_hotbar.bar_1": "Hotbar 2",
...
"ability_hotbar.menu.subcategory_any": "All",
...
"ability_hotbar.menu.tab_all": "All",
"ability_hotbar.menu.style_default": "Style: Default",
...
"ability_hotbar.menu.menustyle_trs_saodark": "SAO Dark",
```

Source: ability-hotbar, `src/main/resources/assets/ability_hotbar/lang/en_us.json` (abridged - the bar names run to bar_9 and the full menu key set sits between these)

The two *All* keys label different strips - `tab_all` the registered-tab
strip above the list, `subcategory_any` the subcategory tabs beside the
search pill. The vocabulary names on those tabs resolve through the rules
above, so a provider translation upgrades the wording without any pack
work.

## Related pages

- [Ability menu](Ability-Menu) - where each label appears.
- [Styles](Styles) - style names are display-name keys too.
- [Config reference](Config-Reference) - the remembered preferences that sit
  alongside these strings.
- [API surface](Api-Surface) - the developer view of tab and style
  registration, whose display name keys follow these rules.
