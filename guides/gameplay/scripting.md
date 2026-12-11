---
type: gameplay
description: Writing chat scripts and macros, from a one-line team call to dances, pet chatter and clickable info windows.
era: [classic]
---

# Scripts and macros

A script is a plain text file full of chat commands. Type its name with a slash in front and
the game runs every line in turn, just as if you had typed them yourself. Scripts can talk in
any channel, play emotes, wait between steps, order your pets around and open windows with
clickable links. They can't fight for you: no attacks, no nanos, nothing that touches another
player or a creature, except for giving orders to pets.

A macro is a button for your shortcut bar that runs one chat command, and that command can be a
script. Together they turn anything you say or do often into a single click.

## Your first script

1. Find the `scripts` folder inside your Anarchy Online folder. If there isn't one, create it.
2. Make a new text file there and call it `hello`, with no file extension. Notepad adds `.txt`
   by default, so remove it.
3. Put one line in the file: `/text Hello from my first script!`
4. In game, type `/hello`. The line shows in your chat window, and only you can see it.

You can edit scripts while you are logged in; the game reads the file each time you run it. A
windowed client makes it easy to switch back and forth while you test.

Pick names that don't clash with an emote or a command, and keep the ones you type by hand
short: `/p` is far quicker than `/pullannounce`.

## How each line is read

Every line is one chat command. A line that doesn't start with a command goes to the channel
that was active in the window you ran the script from, which is how a call meant for your team
ends up in org chat. Start every line that talks with the command for its channel:

| Command | Where the text goes |
| --- | --- |
| `/ text` | Vicinity (note the space after the slash) |
| `/t text` | Your team |
| `/o text` | Your organization |
| `/s text` | A shout |
| `/w text` | A whisper |
| `/me text` | An emote in vicinity |
| `/text text` | Only your own chat window; handy for testing |

`/ch channel` switches the default channel, and the switch stays after the script ends.

## Variables

These are replaced when the script runs:

| Variable | Becomes |
| --- | --- |
| `%t` | The name of your current target |
| `%f` | The name of what you are fighting; empty if you aren't in weapon combat |
| `%m` | Your own name, so one script works on all your characters |
| `%0` | The name of the script itself |
| `%1` to `%9` | The words you type after the script's name |

With a script called `lft` holding `/s Level %1 %2 looking for a team, send a tell!`, typing
`/lft 56 Agent` shouts that you are a level 56 Agent looking for a team.

## Useful commands

| Command | What it does |
| --- | --- |
| `/delay 1000` | Waits; 1000 is one second |
| `/selectself` | Targets yourself |
| `/afk message` | Turns away mode on or off |
| `/lft message` | Turns looking-for-team on or off |
| `/pet command` | Orders your pets: attack, follow, guard, wait, behind, hunt, report, heal, terminate, rename, or `chat "text"` to make them talk |
| `/option name value` | Changes a game setting, such as `ShowAllNames 1`; Shift+Ctrl+F7 lists them all |
| `/showfile name` | Shows a text file in the info window |
| `/start address` | Opens a web address or a program |
| `/voice sound` | Plays a sound from the voice pack |
| `/ignore name` | Adds or removes someone on your ignore list |
| `/camp` | Logs out normally; you must be sitting |
| `/script name` | Runs another script |

Every emote works too; `/help emote` lists them. Click through them all, because some look
nothing like their names suggest.

## Building a script step by step

Say you want to tell your team which creature you just pulled. A first try:

```text
/t Pulling %t, everyone on %t!
```

Saved as `p`, typing `/p` with a Bronto targeted tells your team you are pulling it. You get an
error when you aren't in a team, which is fine for a team call.

To make it stand out in a busy chat, add colour with font tags. Colours are written as
`#RRGGBB`, from `00` to `ff` for each of red, green and blue:

```text
/t <font color="#ff0000">PULL:</font> <font color="#ffff00">%t</font>
```

Keep colour and symbols for calls that matter in a fight, or people learn to ignore them.

## Delays, timing and performances

Without delays every line fires at once. Put a `/delay` between lines to space out speech and
emotes, and test the timing as you go: an emote has to finish before the next one looks right.
This is how people script dances, songs, skits and long AFK jokes.

A buff reminder is a simple timed script:

```text
/w Damage buff landed on %t.
/delay 60000
/w One minute left on the damage buff.
```

## Rules to know

- **One script at a time.** Starting a script stops the one that is running, after its current
  step. A script holding only `/delay 1`, saved as `stop`, is the usual way to end one.
- **Loops.** Make `/script %0` the last line and the script starts itself again, which suits
  dances. Stop it with `stop`.
- **Line length.** Keep each line under 1024 characters. A longer line can crash the client when
  it reads the file.
- **Script size.** Keep the whole file under 4096 bytes. Split a long performance into two
  scripts, with the last line of the first running the second.
- **Macros and variables.** A macro can't pass words to a script, so `%1` to `%9` stay empty when
  a script runs from the shortcut bar.

## Macros

Make a macro with `/macro name /command`, and drag the new button onto your shortcut bar. For
example, `/macro assist /assist` makes an Assist button, and `/macro pull /p` puts the pull
script above on a button. A macro runs one command, but that command can be a script that does
many things.

## Pets

Pet professions can drive their pets from scripts and give them a voice:

```text
/pet chat "Target acquired. Commencing cleanup."
/delay 200
/pet attack
```

The pet also says its usual reply to the order, and it often stays quiet in combat. Lines with
`%t` work best in attack scripts, because those are the ones you always run with a target.

## Info windows and links

A script can print a link that opens the info window. Everything shown in the window has to
fit on a single line of the script:

```text
<a href="text://Line one<br><font color=#ffff00>Line two in yellow</font>">Open me</a>
```

Inside the window you can use:

- `<br>` for a new line, `<u>` to underline and `<div align=center>` to centre.
- `<a href='chatcmd:///assist %t'>Assist</a>` for a link that runs a chat command when
  clicked. These links only work inside the info window.
- `<img src=rdb://21861>` for an item icon, by its icon number, which every item page on this
  site gives.
- `<img src=tdb://id:GFX_GUI_CONTROLCENTER_TARGET_ICON_SELF>` for a picture from the game's
  interface. Custom interface skins may show different art.
- `<a href='itemref://27383/27383/1'>Omni-Med Suit Shirt</a>` for an item link: the low item
  number, the high item number and the QL. Item links also work outside the info window.

Never hand people a link that runs `/quit` or anything else they wouldn't click knowingly.

## Downloads

Zanthyna's script packs from 2004, as she offered them on her site. Unzip a pack into your
`scripts` folder; each one has a README that explains its scripts and which need a target or
extra words after the name.

| Pack | Scripts | What's in it |
| --- | --- | --- |
| [Combat scripts](/themes/rubika-tailwind/assets/downloads/zanthyna/combat_scripts_v2.zip) | 23 | Quick team calls for a fight: calls for help, evac requests, adds, out of nano, lift and direction calls, and several for healers |
| [Pet scripts](/themes/rubika-tailwind/assets/downloads/zanthyna/pet_scripts_v2.zip) | 269 | Her Chat Pack, with a pile of different lines your pet can say with each order, plus pet utility and social scripts |
| [Social scripts](/themes/rubika-tailwind/assets/downloads/zanthyna/social_scripts_v2.zip) | 38 | Dances for male and female characters, song spoofs, AFK jokes and other performances |
| [Utility scripts](/themes/rubika-tailwind/assets/downloads/zanthyna/utility_scripts_v2.zip) | 18 | Buddy list helpers, a `stop` script, a colour tester, replies for new players asking for buffs, and chat bot lookups |

Some utility scripts send tells to the `helpbot` and `itemsnet` chat bots of the time. They
only work if a bot with that name is running on the server.

## Where this comes from

This guide draws on Zanthyna's scripting guide from her site, once the largest collection of
free Anarchy Online scripts, and on the AOWiki's Scripts page.
