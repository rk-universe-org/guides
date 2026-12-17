---
type: gameplay
description: How to roll missions at Rubi-Ka's mission terminals, set the sliders, run them, and use the Chosen reward mode to pick the item you want.
era: [classic]
related: [prk-differences, fixer-credit-farmer]
---

# Rolling missions

Mission terminals in every city on Rubi-Ka hand out missions: dungeons built for you, with
a goal, a cash or experience reward, and often an item. They are good for experience and
money at any level, and you can pick the reward item before you roll.

## The terminals

There are solo and team terminals, and Neutral, Clan and Omni-Tek ones. Right-click one to
open the mission window, then request missions: each request shows five. Click a mission
and accept it.

- Your missions are in the missions panel (Ctrl+4). Right-click one and upload it to the
  map to mark where it is.
- Each mission puts a mission key in your inventory. It can't go in a backpack, and it
  disappears when the mission ends or expires. A duplicator from the Tools kiosk copies it
  for a friend.
- Missions from terminals expire after 48 hours.
- You get missions at several QLs around your level: a level 100 character sees QL 70 to
  QL 180. `/tell helpbot level <your level>` lists them.
- You can roll again every 2 seconds. Tools like Clicksaver, which read the rewards and
  roll for you, are allowed.

## The sliders

The arrow in the mission window opens six sliders that steer what you get:

| Slider | What it changes |
| --- | --- |
| Good / Bad | Good gives more find, observe and retrieve missions; Bad gives more kill missions. |
| Order / Chaos | Order gives more humans and robots (weapons to sell); Chaos more monsters. |
| Open / Hidden | Hidden gives more locked doors and chests, and unlocking them pays well in experience at low levels. |
| Physical / Mystical | Physical gives more fighters; Mystical more nano casters. |
| Head On / Stealth | Head On creatures attack on sight and bring friends; Stealth ones let you sneak past. |
| Money / XP | Whether the reward leans to credits or experience. Most players pick money. |

## Mission types

- **Assassinate:** kill a named target. If the mission hands you a weapon to do it with,
  you must use it: killing the target any other way breaks the mission.
- **Find person:** click the named target and wait a moment.
- **Find item:** click the item (often a small pyramid with a Q) and wait. The quickest
  kind to finish.
- **Recover item:** pick the item up and take it back to the same terminal you got the
  mission from: hold it on your cursor and right-click the terminal.
- **Rescue or repair:** use the item the mission gave you on the container or device.

## Running missions

Get as close as you can by Grid or whom-pah, then run, fly or warp the rest of the way: the
uploaded mission shows on your compass. Locked doors and chests need a lock pick and
Breaking and Entering; a failed try can simply be repeated.

Worth knowing:

- Mission size grows with the mission's QL, so low-level missions are small.
- Chests roll loot close to the mission's QL.
- A team mission gives one random reward to each player, even if you finish it alone.
- The dyna boss of a team mission drops a Nophex Cube one time in five.
- Missions pay well from level 125. Rolling at a terminal in another city than the
  mission's pays more. The [Fixer credit farmer](/guides/gameplay/fixer-credit-farmer) guide
  lists good routes.

## Choosing your reward

Instead of rolling over and over for one item, use the terminals' **Chosen reward** mode:

1. Search for the item you want and pick its QL. A minimum QL applies, and the price
   follows the QL.
2. Roll. Your missions become a chain of 3 stages.
3. Clear each stage. Between stages, the Grid Node lets you choose which way to go next.
4. The last stage pays out the item you chose.

It costs your level times 1,000 credits, or the item's value if that is higher, and you
can run one chain at a time.

- **Spiritech client:** the terminal has a window for it.
- **Original client:** type `.mishroll <item id>`, then roll. `.mishroll status` shows the
  chain, and `.mishroll clear` cancels it.

Find an item's id in the [item database](/items).
