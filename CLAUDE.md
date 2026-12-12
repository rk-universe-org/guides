# Guides repository instructions

Read `README.md` first: it holds the layout, writing rules, front matter schema and checks.

## Item tables

- Every table that lists items has an icon column to the left of the item column, every
  time, with the item's icon in each row:
  `| {{icon:<aoid>}} | {{link:<aoid>}} |`.

## Item lists

- Every list of game items (items, nanos, perks) starts each entry with the item's game
  icon instead of a list bullet: write the entry as `- {{item:<aoid>}}: text`. The theme
  hides the bullet on list entries that start with an icon.

## Items in text

- Whenever a game item is mentioned inline, anywhere in a paragraph or sentence, its game
  icon comes right before it, every time it's mentioned: write it as `{{item:<aoid>}}`.
- Link items to the site's own item and nano pages through the tags, never to other item
  sites.

## Sources for Project Rubi-Ka

Read these when writing or checking a guide. They say what Project Rubi-Ka has added,
changed or doesn't have yet compared with the game's patch 18.4:

- The PRK changelog: <https://project-rk.com/pages/changelog/>. Fetch it again for newer
  entries.
- Faffy's PRK guide, `sources/PRKChanges.md`, which is older than the changelog in
  places. The `sources/` folder isn't published to the site.

Where they disagree, the changelog wins. In-game checks win over both, and both win over
guide sites written for the live game. Content that isn't on Project Rubi-Ka gets the
not-available marker (`prk_unsupported: true` or the `{prk-unsupported}` token), never a
comparison with the live game.
