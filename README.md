# Rubi-Ka Universe docs and guides

The docs and guides published on [rk-universe.org](https://rk-universe.org), the fan site
for Project Rubi-Ka. The site reads this repository from GitHub after every push to `main`
and renders the Markdown; pages are never edited on the site itself.

## Layout

```text
docs/                  installing, connecting, how Project Rubi-Ka differs from live AO
  toc.yaml             the docs' navigation and page order
  index.md             the docs' front page
guides/                game guides, one topic per page
  toc.yaml             names the front page; the menu comes from front matter
  index.md             the guides' front page
  <type>/<slug>.md     one guide, filed by type (locations/, quests/, professions/, ...)
  <type>/images/<slug>/  that guide's screenshots and maps
```

`docs/` is published at `/docs` and `guides/` at `/guides`; a page's URL is its path
without `.md`.

## Writing pages

- One Markdown file per page, one topic per page: a quest line, a quest, an enemy or a
  location each get their own page. A location page is a hub: a short overview and the
  links the site builds from front matter, not the content of its quests.
- Add every docs page to `docs/toc.yaml`, or it won't appear in the navigation. The guides'
  menu is built from their front matter.
- Link to pages in the other folder with site URLs (`/docs/...`, `/guides/...`).
- The site shows an "Edit this page" link to the page's file here.
- Write guides from game facts in your own words. Don't copy text from other sites.
- Name items and nanos with a tag holding their aoid; the site fills in the icon, the name
  and a link to its item or nano page:
  - `{{item:<aoid>}}`: icon and linked name
  - `{{icon:<aoid>}}`: icon only
  - `{{link:<aoid>}}`: linked name only
  - Add `label="..."` to show your own wording, or `link="..."` to link somewhere else,
    such as a section of the guide: `{{item:<aoid> label="Insipid Ring" link="#the-rings"}}`.

  Never copy item icons into the repository.
- An image's alt text is shown as its caption: write `![Mob locations](images/...)`, not a
  separate caption line.

## Guide front matter

Every guide starts with YAML front matter. A page without `type` (such as `index.md`) is
not a guide.

```yaml
---
title: Hollow Island
type: location
description: A short summary for cards and search.
parent: nascence
era: [shadowlands]
---
```

| Field | Used by | Value |
| --- | --- | --- |
| `type` | all | `profession`, `build`, `location`, `mob`, `dynaboss`, `encounter`, `raidboss`, `questline`, `quest`, `tradeskill`, `gameplay`, `mission` or `holiday`. Key quests are quest lines. The enemy types are explained below. |
| `title` | all | Optional; the first heading is used without it. |
| `description`, `level`, `faction`, `patch` | all | Card fields. |
| `prk_unsupported` | all | `true` shows a "Not available on Project Rubi-Ka yet" notice. |
| `era` | all | List of tags: `classic`, `notum-wars`, `shadowlands`, `alien-invasion`, `lost-eden`, `legacy-of-xan`. |
| `professions` | all | List of profession slugs the guide is for. |
| `parent` | locations, encounters, raid bosses, quests, quest lines | Slug of the location containing it. Locations form a tree this way; files stay flat in `guides/locations/`, so moving a location never changes its URL. An encounter uses it when it is in one region only. For enemies, see "Where enemies belong" below. |
| `found_in` | mobs, dynabosses, encounters, locations | List of location slugs. A mob or dynaboss lists every region it is in, and so does an encounter in several; see "Where enemies belong" below. A location lists the places it is reached from, such as a dungeon with an entrance in several cities: the sidebar lists it under each of them, and not at the top. |
| `category` | locations | `outdoor`, `garden` (sanctuaries too), `dungeon`, `raid` (an open area a raid takes place in), `city`, `building` (inside a city) or `shop`. It picks the menu's submenu. Without it a location takes its parent's, so every location at the top of the tree needs one. |
| `category` | gameplay | `professions` (guides for one profession) or `gear` (getting or choosing equipment). It picks the menu's submenu. Without it the guide stays at the top of Gameplay. |
| `group` | all but locations | Slug of the guide this one sits under in the menu. Both have the same type, and a group can't be inside another. |
| `instanced` | locations | `true` for instanced dungeons. |
| `playfields` | locations | Playfield names, spelled as in TinkerTools' mob data, used to place mobs. |
| `line`, `step` | quests | The quest line's slug and the quest's place in it, from 1. |
| `step` | locations | The location's place among its sibling locations, from 1, such as a dungeon's sections in the order you reach them. Numbered ones come first; the rest follow by title. |
| `profession` | builds | Slug of the profession hub. |
| `skill_priorities` | professions, builds | Ordered skill names for the in-game skill priority list. |
| `bands` | builds | Level bands, see below. |
| `mobs` | enemies | Mob ids the guide covers. |
| `items` | all | Notable item aoids. On a location, enemy, quest, quest line, mission or tradeskill, list only items the guide tells you how to get or make: their item pages link back to it under "Where to get it". Leave out ingredients that another guide covers. |
| `sells` | locations | Aoids of the items a shop on that page sells; the item and nano pages link back to it. |
| `sellers` | locations | The people and terminals selling there, see below. |
| `chain`, `grade` | shops | Slug of the shop chain's page, and `basic`, `advanced` or `superior`. The shop's page then lists the chain's terminals. |
| `related` | all | Slugs of other guides to link, where the rules above don't link them. |

A guide's slug is its file name without `.md`, and slugs are unique across all guides.

Enemies have four types, each a submenu of Enemies:

| Type | Folder | One page covers |
| --- | --- | --- |
| `mob` | `guides/mobs/` | A kind of ordinary enemy. |
| `dynaboss` | `guides/dynabosses/` | A mob family's dynabosses: bosses without a name of their own that come back in the same place, or one such boss found in several places. List every camp in a table. Loot that any dynaboss can drop has its own gameplay pages in the Gear category. |
| `encounter` | `guides/encounters/` | One named enemy, dungeon bosses included. |
| `raidboss` | `guides/raidbosses/` | One boss that you gather a raid for: a full team or several. |

### Where enemies belong

Every enemy page follows these rules, so players find the same structure everywhere:

- **Mobs and dynabosses** use `found_in`, even for one place, and list every region they are in.
  The menu shows them inside each of those regions.
- **Named encounters** use `parent` when they are in one region, and `found_in` when they are in
  several. Never use both.
- **Raid bosses** are unique and use `parent`, with the one region they are in.
- An enemy with a proper name, such as Athlar or Eradicus, is always a named encounter, however many
  places it is in. One without, such as the Beefy Spider, is a dynaboss. When it isn't clear which
  it is, a name in more than three places is a dynaboss, and for one in two or three places, ask
  before adding the page.
- Two enemies that share a name but differ in loot and difficulty are separate named encounters,
  each with its own page.
- Use the smallest location that holds the spot: the region, not its zone. Use the zone only for
  an enemy that stands outside every region.
- Every mob, dynaboss and encounter named in a location's table has its own page, and the table
  links to it.

### Maps on dungeon pages

A dungeon's maps go at the top of its page: right after the introduction, as a `## Maps` section
(`## Map` for a single one) before every other section.

### Enemies in location tables

Use the same names as the menu: the heading is `## Mobs` and the column `Mob`, never
"Creatures". Each enemy has one row, and everything it drops goes in that row, as on the
Temple of Three Winds pages:

```markdown
## Mobs

| Mob | Level | Where | Drops |
| --- | --- | --- | --- |
| [Mob's Name](/guides/mobs/mobs-name) | 10 | 100 x 200 | {{item:12345}} {{item:23456}} |
```

Write every drop as an `{{item:}}` tag, with a space between them, and repeat the full list in
every row. Name the items: no "weapons" or "gems" without saying which.

An enemy's own page lists only what is special to it, in a `## Drops` table with an icon column.
For the loot it shares with the enemies around it, such as weapons, armour, nano crystals, gems and
parts, it links to the table on each location's page.

A location's `sellers` list holds only the sellers standing in that place, not those in its
sub-locations:

```yaml
sellers:
  - {name: Person's Name, at: 100 x 200, goods: Medical supplies, sells: [12345, 23456]}
  - {terminal: maps-terminal, at: by the gate}
  - {terminal: agent-implants-terminal, grades: [basic]}
```

- A person has a `name`. `goods` says in a few words what they sell; `sells` lists the aoids,
  and those item pages link back.
- A terminal is the slug of its page, which says what it sells.
- `at` is where the seller stands, and is optional.
- `grades` is for a shop chain's page: the grades of shop that have the terminal. Leave it out
  when all of them do.

A build's `bands` list runs from low to high levels without overlapping:

```yaml
bands:
  - levels: 1-60
    skill_priorities: [Pistol, Ranged Init]
    weapons: [{aoid: 12345, ql: 50}]
    armour: [{aoid: 23456, ql: 50}]
    symbiants: [{aoid: 34567, ql: 60}]
    implants: [{slot: head, ql: 50, shiny: Pistol, bright: Ranged Init, faded: Treatment}]
    nanos: [45678]
    perks: [{line: Perk Line Name, level: 4}]
    note: Optional text.
```

`skill_priorities` inside a band replaces the build's list from that band on.

Skill names are the abilities and skills as TinkerTools names them (`Body Dev.`,
`Nano Pool`, `Pistol`, `MG/SMG`, `Ranged Init`, `Computer Literacy`, ...); the site's
plugin lists them in `classes/Skills.php`.

## Checks

The site rebuilds its guide index after every refresh and lists what it can't use under
Settings > Guide index problems: unknown types, duplicate slugs, unknown `parent` or
`related` slugs, loops in the location tree, a `parent` that isn't a location, an enemy without a
place or with `parent` and `found_in` the wrong way round, a `line`
that isn't a quest line, missing or duplicate steps, a build whose `profession` isn't a
profession hub, unordered, overlapping or malformed bands, unknown or repeated skill names,
ids that aren't numbers, and item tags whose aoid isn't in the item database. The page still renders; only the broken link is left out.
