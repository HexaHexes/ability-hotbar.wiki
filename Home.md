# Ability Hotbar wiki

> **Audience:** both

Ability Hotbar gives the Tensura RPG pack one bar for every combat ability:
Tensura skills and magic, Iron's Spells spells and battlewills, all assigned,
selected and triggered from a single configurable hotbar that sits alongside
the vanilla one.

Audience splits two ways. The players and modpack makers pages describe the
menu and the bar as a player sees them, plus every setting and its default.
The developer pages carry exact signatures copied from the source, for mods
registering a bar, content, scope or style. `Styles` and `Config reference`
serve both halves and say so on their audience line.

Documented against the 1.0.0-alpha line (exact version: gradle.properties);
contracts may move under the breaking policy.

## Pages

| Page | Audience | Covers |
|---|---|---|
| [Ability menu](Ability-Menu) | modpack maker | Header, filters, tabs, rows, hover metadata, the bottom stack |
| [Configuring the bar](Configuring-the-Bar) | modpack maker | Every display setting, its default and its effect |
| [Localising](Localising) | modpack maker | Translation-key conventions and the prettified fallbacks |
| [Styles](Styles) | both | Menu styles and bar texture styles, player half then developer half |
| [Content bars](Content-Bars) | developer | Content-bar registration, cell and chrome expectations, sprite recipe |
| [Developer guide](Developer-Guide) | developer | Assignable vs content bars, scopes, the query layer, integration seams |
| [API surface](Api-Surface) | developer | Every public seam's verbatim signatures and per-parameter contracts |
| [Config reference](Config-Reference) | both | Every option from both config files as a table |

## Repo docs

The repository holds the deeper material; these pages link out instead of
restating it:

- [agents/REPO.md](https://github.com/HexaHexes/ability-hotbar/blob/main/agents/REPO.md)
  - repo rules, menu layout and filtering notes, style and label contracts,
  unlock gating, gotchas.
- [README.md](https://github.com/HexaHexes/ability-hotbar/blob/main/README.md)
  - the player-facing pitch, controls, persistence and dependency table.
- Source: `src/main/java/org/bitwisemadness/abilityhotbar/` - exact
  signatures live there; this wiki copies them verbatim.

The menu opens on the **grave accent** key (left of 1, rebindable in vanilla's
Controls screen under **Ability Hotbar**). Every change it makes is
server-validated: the screen asks, the server answers, and the screen repaints
from that answer. Start at [Ability menu](Ability-Menu) for in-game use, at
[Developer guide](Developer-Guide) for an addon's features, or at
[API surface](Api-Surface) for the exact signatures.
