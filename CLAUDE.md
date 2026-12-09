# Guides repository instructions

Read `README.md` first: it holds the layout, writing rules, front matter schema and checks.

## Item tables

- Every table that lists items has an icon column to the left of the item column, every
  time, with the item's icon in each row (Joe, 2026-12-08):
  `| {{icon:<aoid>}} | {{link:<aoid>}} |`.

## Item lists

- Every list of game items (items, nanos, perks) starts each entry with the item's game
  icon instead of a list bullet (Joe, 2026-12-08): write the entry as
  `- {{item:<aoid>}}: text`. The theme hides the bullet on list entries that start with
  an icon.

## Items in text

- Whenever a game item is mentioned inline, anywhere in a paragraph or sentence, its game
  icon comes right before it (Joe, 2026-12-08), every time it's mentioned: write it as
  `{{item:<aoid>}}`.
- Link items to the site's own item and nano pages through the tags, never to other item
  sites (Joe, 2026-12-09).
