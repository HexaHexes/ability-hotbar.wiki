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
| Subcategory | the tag key again | `type:unique` looks for `ability_hotbar.tag.type.unique`. One provider translation covers both the tag text and the subcategory tabs. |
| Provider (mod) | `ability_hotbar.provider.<namespace>` | Used where the provider's name is shown. |
| Stat label | the provider's own key | Stat keys are provider-owned, like an ability's display name. Untranslated, the key's last segment is prettified: `mymod.stats.cooldown` reads as `Cooldown`. |
| Tab name | the provider's own key | Registered menu tabs behave the same way: untranslated, the last segment of the key is prettified. The tab text never renders as a raw key. |
| Bar name | the bar owner's key | Built-in bars use `ability_hotbar.bar_0` .. `ability_hotbar.bar_9` (*Hotbar 1* .. *Hotbar 10*). A registered bar shows the key its owner declared; an id nobody knows shows the raw id as a diagnostic, never an invented name. |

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
| `ability_hotbar.menu.*` | Menu title, search hint, the subcategory-tab *All*, the *All* tab, *Clear slot*, the hint line, *No abilities match.*, style names, toggle labels |
| `ability_hotbar.configuration.*` | Configuration screen names and tooltips |
| `ability_hotbar.anchor.*`, `ability_hotbar.status_anchor_mode.*` | Position and status-height option names |
| `ability_hotbar.bar_0` .. `ability_hotbar.bar_9` | Built-in bar names |
| `key.categories.abilityhotbar`, `key.abilityhotbar.*` | Controls-screen category and key names |

Translations for other languages live in their own files.

## Related pages

- [Ability menu](Ability-Menu) - where each label appears.
- [Styles](Styles) - style names are display-name keys too.
- [Config reference](Config-Reference) - the remembered preferences that sit
  alongside these strings.
