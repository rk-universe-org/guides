---
type: gameplay
description: What sets Project Rubi-Ka apart, from where you start and its own commands to its new weapons, items and quests.
era: [classic]
related: [starting-a-faction, 000-weapons, newcomer-weapon-upgrades, icc-shuttleport]
---

# PRK differences

Project Rubi-Ka runs the game at patch 18.4 and builds on it with its own content, commands
and fixes. This page gathers what is particular to the server. The
[changelog](https://project-rk.com/pages/changelog/) has every change as it lands.

## House rules

- Automated play and keeping several characters in sync are bannable, in any form.
- Exploiting a bug or loophole is bannable. Report bugs instead (see the commands below).
- You can run at most 2 game clients at once.
- One key does one action: binding several actions to a single key is bannable.
- The server can be wiped at any time.

## Clients

The original game client works on Project Rubi-Ka through the PRK launcher. Spiritech, the
server's own client, is in open beta for Windows, Linux and macOS, with its own launcher. It
adds a scalable interface, a search box for your inventory, bank and shop windows, and
backpacks you can rename, with the names kept on the server.

Spiritech also has:

- **Account bank:** credits and items in one bank that all your characters reach, on every
  game account you have. Its terminal is in [Newland City](/guides/locations/newland-city).
- **Settings Sync:** the server keeps your settings, hotbars and macros, so they're the same
  on every PC. Another character's settings can be copied over too.
- **Add-ons:** windows can be swapped for add-on versions. Modern UI, Spiritech's own
  suite, restyles nearly every window, from the hotbar and chat to the inventory, maps and
  team window. Community add-ons work the same way. The Spiritech launcher installs
  published add-ons; a package folder can also go in the client's `UI/Addons` folder by
  hand. Restart the client afterwards, then pick which package draws each window under
  Options > Interface & HUD > UI packages. The choice is kept on that PC and starts with
  your next login, and Options can put every window back to the built-in one. Add-ons that
  open windows of their own appear in the Control Center under Actions > Addons.
- **Screenshots:** one key hides the whole interface.
- **Local map** you can zoom.
- **Options:** windows and the HUD snap into place, Ctrl+Alt+F shows the frame rate, which
  you can cap at up to 200, and there's a Control Center minibar and inverted mouse look.

- **Weather** outdoors: rain, wind and thunderstorms. Rain leaves puddles, but not under
  roofs or bridges. Options > Graphics > Weather turns the rain effects down or off.
- **AFK:** `/afk`, and you go AFK by yourself after 3 minutes idle. Turn that off in
  Options > Gameplay.
- **Camera:** the numpad turns, zooms and resets it.
- **Planet Map:** double left-click zooms in and double right-click zooms out, keeping your
  view. You can drag it past the window edge, and its mission button greys out when your
  mission is on another map.
- **Perks:** Shift-click a perk to see what it does, with a link to the special it unlocks.
- **Chat:**
  - Channel colours from a colour picker, and the font and size of your choice.
  - Filters for nano you receive and for health and nano you give, shown in the Combat
    window to begin with.
  - Faction changes and rank changes in System chat.
  - A line when a nano program runs out.
  - Loot lines that say whether they're team or vicinity loot.
  - Clicking a window's messages moves you to its input box, where you can click to place
    the cursor and drag or Shift-click to select.
  - Transparent windows fade only the background, and come back while your mouse is over
    them.
  - Tabs with unread messages show their name in red.
- **Item rarity:** nearly every item has a loot rarity that colours its name, its icon and
  its chat links. Options > Interface & HUD > Item rarity turns the glows and colours off.
- **Pets:** pet names show their colours on nameplates. `/pet rename` takes colour tags such
  as `{red}`, `{skyblue}` and `{link}`, for example `/pet rename {red}Re{blue}bel`.
- **Shortcut bars:** the mouse wheel moves a bar one row at a time.
- **Info and tooltips:** the Info window for a nano crystal shows the crystal first, then the
  nano program in it. Item tooltips also show while an item is on the mouse cursor.
- **NPC trade:** items you put in the trade window leave your inventory until they're
  taken back or refused.
- **Macros:** `/macro` puts the new macro on your cursor, so you choose where it goes.

Accounts are made on the [Player Portal](https://portal.project-rk.com/). It also has an
item search covering your account bank and every character on your accounts.

## Where you start

A new character arrives in a welcome hall with three ways out:

- **[ICC Shuttleport](/guides/locations/icc-shuttleport):** run straight down the hall and
  into the tunnel. Keepers and Shades can start here too.
- **Jobe:** down the hall and to the right, take the teleporter on the right at the far end
  of the room to the Jobe backyard.
- **The backyards:** talk to the Pioneer Historian just before the Jobe tunnel.

Leaving ICC Shuttleport takes you to your side's starting city:
[Rome Blue](/guides/locations/rome-blue) for Omni-Tek,
[West Athen](/guides/locations/west-athen) for the Clans and
[Borealis](/guides/locations/borealis) for neutrals (see
[choosing a side](/guides/gameplay/starting-a-faction)). Leave the island at level 9 or
later. On the island, bringing Antonio Stacklund
[Blackmane's Belt](/guides/quests/blackmanes-belt) also earns you the {{item:295705}}, a
ground vehicle.

## Getting around

- `.stuck` takes you to Newland City, once every 30 minutes.
- **Jobe:** the whom-pahs to the Jobe Platform are in Borealis,
  [Rome Green](/guides/locations/rome-green) and Old Athen
  (see [Jobe](/guides/locations/jobe)).
- **Temple of Three Winds:** Windcaller Karrec, by the whom-pahs at
  [Stolt's Trading Outpost](/guides/locations/stolts-trading-outpost) in Newland Desert, lets
  you use the temple portal for 1,000 credits. Windcaller Cerrak does the same in
  [Rome Green](/guides/locations/rome-green). See
  [the temple](/guides/locations/temple-of-three-winds).
- **Steps of Madness:** Zyvania Bagh in Newland City gives access to the
  [Steps of Madness](/guides/locations/steps-of-madness).

## Monsters

- Most monsters outdoors notice you at about 18 m.
- Monsters stop chasing you 50 m from where they started, so you can't drag them far.
- A monster with a ranged weapon shoots from a distance, and casters cast often and hit
  hard.
- A playfield nobody has visited for a while takes some time to fill. If the monsters or
  people you expect aren't there, wait a moment.

## Missions

Solo and team missions are open, in Rubi-Ka and the Shadowlands. You can also choose the
reward before you roll: the terminal's Chosen reward mode in Spiritech, or
`.mishroll <item id>` on the original client (with `.mishroll status` and
`.mishroll clear`).
Pick the item and QL, and your missions become a chain of 3 stages that ends with that
reward. It costs your level times 1,000 credits, or the item's value if that is higher, and
you can run one chain at a time. Find an item's id in the [item database](/items). See
[Rolling missions](/guides/gameplay/missions) for the terminals and sliders.

## Content you can play

- Alien Invasion, including city raids. Only one piece of alien armour can be worn at a
  time.
- The static dungeons on Rubi-Ka and in the Shadowlands.
- Pandemonium, and an instanced copy of it for each raid with an 18-hour lockout. All the teams
  in a raid are listed in the Raid window.
- The Sector 35 raid: hold the service towers through nine waves of Ensigns, then defeat the
  Generals.
- Battle Stations for levels 20 to 49 and 215 to 220. The sign-up terminals are in Borealis,
  Newland City, Newland and Andromeda, and each one serves both stations. The Battle Station
  window queues you, and during a battle it shows a map of the control points and the scores.
  A battle there won't mark you for PvP, and a death there loses you no experience. Battles
  give no Victory Points yet.
- Christmas: decorations in the cities, Antleets and Iceleets roaming, and Santa Leet in
  Old Athens.
- [Dark Ruins](/guides/locations/dark-ruins), the [Biodome](/guides/locations/biodome) and the
  Crypt of Home.
- The Rubi-Ka placeholder bosses and the Mercs camp.

- Notum Wars {prk-unsupported}
- Lost Eden {prk-unsupported}
- Legacy of Xan {prk-unsupported}
- Organizations {prk-unsupported}

## Trading and services

- **GMI:** the Global Marketplace Interface terminals take buy and sell orders, up to 30 of
  each. Players can also post tradeskill work orders there for a crafter to complete. In
  Spiritech, clicking a price under Price levels fills in your offer price.
- **Buff pills:** Derek Pofier, outside the [Fair Trade](/guides/locations/fair-trade) shop
  in Borealis, sells empty buff pills at 100,000 credits for a stack of 3. Someone who can
  cast the buff right-clicks a pill to fill it. A filled pill holds 3 doses, is unique, and
  ends as soon as you fight or take damage. Pills can be traded on the GMI. Check your NCU
  before you take one, or the dose is wasted.
- **Target dummies:** a target drone range in Newland City has six dummies at different
  Armour Class values. Hit one and it tells you your damage after 60 seconds.

## Making credits

- **Levels 1 to 9:** on ICC Shuttleport, the [Cargo Droids](/guides/mobs/cargo-droid) and
  [Waste Collectors](/guides/mobs/waste-collector) drop the {{item:259988}}, which sells
  well, and the island's dyna bosses drop jewellery worth a lot. Don't overdo it: credits
  come faster on the mainland.
- **Level 10:** turning in all 8
  [robot shoulderpad parts](/guides/quests/robot-shoulderpads-parts) from the island on the
  mainland pays 20,000 credits.
- **Levels 10 to 25:** clan and neutral characters can take
  [Levon Karubian's quest](/guides/quests/levon-karubian-camelot), outside the Borealis
  subway. It sends you to Sir Bedivere in [Camelot Castle](/guides/locations/camelot-castle)
  in Avalon, for 10,000 credits, and it can be repeated.
- **Levels 60 to 100:** the [Vow of Truth quests](/guides/questlines/vow-of-truth) in
  Elysium pay between 200,000 and 1,000,000 credits each.
- **Missions:** they pay well from level 125 on. Rolling at a terminal in another city than
  the mission's pays more.
- **Levels 30 to 50:** a bottle of {{item:275083}} for
  [Like Fine Wine](/guides/quests/like-fine-wine) pays 25,000 credits, and the quest can be
  repeated.
- **Levels 20 to 100:** Shadowlands dyna bosses drop pocket boss patterns that sell well,
  and some Shadowlands creatures drop pearls; cut a pearl before you sell it.

## Weapons

[-000 weapons](/guides/tradeskills/000-weapons) are bought with Weapon Data Fragments, which
drop from the humanoids in the [Condemned Subway](/guides/locations/condemned-subway) and the
cultists in the [Temple of Three Winds](/guides/locations/temple-of-three-winds).
Upgrading them needs half the usual Weapon Smithing.

Weapons added on Project Rubi-Ka:

| Icon | Weapon | Skill | Drops from |
| --- | --- | --- | --- |
| {{icon:500031}} | {{link:500031}} | Melee Energy | the [Integrated Emissary](/guides/encounters/integrated-emissary), before Vergil Aeneid in the [subway sewers](/guides/locations/condemned-subway-sewers) |
| {{icon:500020}} | {{link:500020}} | Melee Energy | [Reverend Hyuan](/guides/encounters/reverend-hyuan), in the [Temple of Three Winds](/guides/locations/temple-of-three-winds) |
| {{icon:500107}} | {{link:500107}} | Melee Energy | Commander Jocasta, in the Cyborg Barracks |
| {{icon:500030}} | {{link:500030}} | Ranged Energy | [Eumenides](/guides/encounters/eumenides), in the subway |
| {{icon:500026}} | {{link:500026}} | Ranged Energy | [Khalum](/guides/encounters/khalum) |
| {{icon:500110}} | {{link:500110}} | Ranged Energy | [T.I.M.](/guides/encounters/tim), in the Foreman's Office |
| {{icon:500108}} | {{link:500108}} | MG/SMG | the Acorash-type Figment of Imagination, in the [Steps of Madness](/guides/locations/steps-of-madness) |
| {{icon:500109}} | {{link:500109}} | MG/SMG | combine the Beta Ejector with the {{item:156770}} from the [Bodyguards](/guides/mobs/bodyguard) |
| {{icon:500022}} | {{link:500022}} | Rifle | [Reverend Dashell](/guides/encounters/reverend-dashell), in the [Temple of Three Winds](/guides/locations/temple-of-three-winds) |
| {{icon:500027}} | {{link:500027}} | Shotgun | the healing female [cultists](/guides/mobs/cultist) with shotguns in the temple |
| {{icon:500028}} | {{link:500028}} | Bow | Jealousy, in the [Steps of Madness](/guides/locations/steps-of-madness) |
| {{icon:500021}} | {{link:500021}} | Pistol | the nuking male nanomage [cultists](/guides/mobs/cultist) with pistols in the temple |
| {{icon:500025}} | {{link:500025}} | 2h Blunt | the Atrox [cultists](/guides/mobs/cultist) with hammers in the temple |
| {{icon:500111}} | {{link:500111}} | Piercing | the Research Technicians past the last teleporter in the [Foreman's Office](/guides/locations/foremans-office) |

## Items

- Shift + right-click tradeskilling bumps the result as high as your Tradeskill allows. Use
  the Tradeskill window to pick a lower QL.
- {{item:500015}}: a HUD for shotgun and rifle users that lowers every other weapon skill.
  Its recipe starts with a {{item:500016}} from the [Neural Burnouts](/guides/mobs/neural-burnout)
  and [Melded Patterns](/guides/mobs/melded-patterns) in the subway; the other parts are sold
  in Fair Trade's tradeskill department.
- {{item:500034}}: a social coat from the
  [Integrated Emissary](/guides/encounters/integrated-emissary), very rarely.

Five special arrows are made from the Nightmare Ethers of the
[Steps of Madness](/guides/locations/steps-of-madness), the way bow special arrows are
normally made. They need a bow equipped and 171 Bow Special Attack:

| Icon | Arrow | Ether | Effect |
| --- | --- | --- | --- |
| {{icon:500039}} | {{link:500039}} | {{item:274961}} | lowers the target's attack rating for 15 seconds |
| {{icon:500038}} | {{link:500038}} | {{item:274960}} | fire damage over time to everything within 20 m |
| {{icon:500040}} | {{link:500040}} | {{item:274959}} | roots the target for 7 seconds |
| {{icon:500042}} | {{link:500042}} | {{item:274879}} | drains health and nano every second |
| {{icon:500041}} | {{link:500041}} | {{item:274958}} | damage over time that may make the target flee |

## Quests

The [Welcoming Cultist](/guides/quests/welcoming-cultist), outside the
[Temple of Three Winds](/guides/locations/temple-of-three-winds), gives three
missions: kill the main bosses of each of the temple's paths. Each pays experience, tokens
and nano crystals of two-hour composite buffs, and after all three he gives a HUD item that stops the
cultists attacking you. His hand-ins close after level 65.

## Professions

- **Keepers** have cheaper Melee Energy and a Melee Energy buff line.
- **Fixers** get a nano that summons a usable Grid terminal, and their short heal over time
  nanos heal the whole team.
- **Implants** can only be changed with Surgery Clinic access. Shades can still swap their
  spirits anywhere.
- Damage bonuses from items also add to damage over time, spread across the ticks.
- From level 205, each Shadowlevel takes 600,000 Shadowlevel experience, which lets a
  level 220 character reach the full IP for that level.

## Commands

- `/tell roz help`: the server's helper bot and its command list, including `level`,
  `whompah`, `whereis`, `info`, `stats`, reminders and playfield IDs for map waypoints.
- `/tell roz find <search>`: the Player Portal's item search, run from the game.
- `/tell roz guide <words>`: search AO-Universe guides in the game; `/tell roz guide` alone
  to browse them.
- `.bug`: report a bug (see [Reporting bugs](/guides/gameplay/reporting-bugs)). Check
  Known Issues on the Player Portal first, and say exactly how to make it happen.
- `.stuck`: go to Newland City, once every 30 minutes.
- `.mishroll`: choose a mission reward (see Missions).
- `.online` lists everyone online by profession; `.online pf` by where they are.
- `.roll <number>`: roll from 1 to that number, shown to people near you or your team.
- `/team loot all|leader|alpha|roll`: the team leader picks how loot is shared. In roll mode
  the whole team or raid rolls Need, Greed or Pass on Enhanced items and better; set the
  lowest rarity rolled for with `/team loot roll all|white|green|blue|purple`. A won NODROP
  item can be taken, released, or forfeited to the next highest roller.
- `/pet rename <name>`: rename your pet, with colour tags (see Clients).
- `.leaderboard`: the highest-levelled characters on the server.
- `.morph off`: keep the benefits of shape-changing nanos without the new shape.
- `/ignore <name>`: blocks that player's tells, chat, invites and duel challenges on all
  their characters, alts included, for all of yours. `/ignore list` shows who you ignore,
  and the same command again lets them back.
