# **FAFFY’S PRK GUIDE**

**Wipe date:** Could be any day, at any time  
**Automated play and multi-character sync of any form are bannable offences on PRK**  
Avoid any form of exploits\! Bans will be issued for exploiting any existing bug or loophole

Quick Links  
[Project Rubi-Ka](https://project-rk.com/): Original website, with invite link to discord  
[PRK TinkeringIdiot](https://prk.tinkeringidiot.com/items): Item Database for PRK updated to \~18.4, including all new PRK-specific items  
[Rubi-Ka Universe](https://rk-universe.org/): Guides for Project Rubi-Ka, including the [ICC Shuttleport (Noob Island) guide](https://rk-universe.org/guides/locations/icc-shuttleport)  
[PRK Feature Status](https://docs.google.com/spreadsheets/d/1Jbm1bIK0M9KBQ-wLFQGlU0xOFZ-Q7C-4K29KXYzP9po/edit?gid=0#gid=0): Tracker of PRK completeness

# Contents

[Introduction](#introduction)  
[Launching the Game](#launching-the-game)  
[What is different in PRK at the moment?](#what-is-different-in-prk-at-the-moment?)  
[What is patch 18.4?](#what-is-patch-18.4?)  
[Tutorial and Noob Island](#tutorial-and-noob-island)  
[How to make Credits](#how-to-make-credits)  
[.mishroll command](#.mishroll-command)  
[New Weapons](#new-weapons)  
[New Items](#new-items)  
[New Quests](#new-quests)  
[List of In-game Commands](#list-of-in-game-commands)

# Introduction {#introduction}

HOI\! This guide serves to ease people’s transition from the live AO server to the PRK server. As such, it will assume a level of familiarity with the base AO game, and not touch on the basics like controls, character building, twinking, IP distribution, or levelling progression. Instead, it highlights the differences between the live server and the PRK server, and lets you decide on what weapon choice or levelling route you want to take.

Be sure to join the Project-Rubika discord server for updates and get your questions answered\! The discord invite link can be found on the main page: [Project Rubi-Ka](https://project-rk.com/)

# Launching the Game {#launching-the-game}

Steps for playing on PRK:

1. Join the discord via the link from the main website. [https\://project-rk.com/](https://project-rk.com/)  
2. Create an account. [https\://portal.project-rk.com/](https://portal.project-rk.com/)  
3. Download the client [https\://discord.com/channels/631914882731606025/1183950093666230422](https://discord.com/channels/631914882731606025/1183950093666230422)  
4. Install. Ensure you install into a different directory from your live AO files

# What is different in PRK at the moment? {#what-is-different-in-prk-at-the-moment?}

A full list of what features are currently available in PRK can be found here:  
[PRK Feature Status](https://docs.google.com/spreadsheets/d/1Jbm1bIK0M9KBQ-wLFQGlU0xOFZ-Q7C-4K29KXYzP9po/edit?gid=0#gid=0)

For new additional major features, in summary:

* New weapons, bow special attacks, and HUD items added. \-000 upgradeable weapons are buyable using special tokens dropped from dungeon mobs (see [New Weapons](#new-weapons) and [Items](#new-items))  
* New quests added (see [New Quests](#new-quests))  
* Additional mini boss in Subway  
* Keepers have cheaper Melee Energy, and have a ME buff line  
* Fixers get a new nano that allows them to spawn a usable grid terminal  
* Fixers short HoTs are now casted team-wide  
* \+dmg items now apply to Damage-over-Time, and is spread out across the DoT ticks  
* .stuck teleports you to Newland City, and has a 30 minute cooldown  
* .mishroll command allows you to immediately roll a rollable item of your choice for a hefty fee

For what is missing at the moment, in summary:

* No SL Statics yet   
* No SL progression beyond Inferno. Inferno boots questline is bugged  
* Some SL quest lines don’t work. Please make a bug report if you’re stuck on any step in any SL quest  
* No NW/AI/LE/LoX. No LE nanos for any profession. No Battlestations  
* No daily missions (and no plans to implement dailies on PRK at all)  
* No organizations  
* No keybinding of more than 1 action to 1 key. This has been deemed a [bannable offence](https://discord.com/channels/631914882731606025/631914882731606027/1493254909058089011)

And here are also some notable server differences compared to live:

* All mobs leash at a 50m range, so mass kiting is no longer possible  
* You are limited to 2 open clients at any point of time  
* Mob AI is different. If the mob has a ranged weapon, it will fire from afar. Mobs cast more often   
* When entering a new empty area, the server takes a while to populate. If you don’t see NPCs/mobs in the area you’re expecting, just wait a while and they will appear

In addition, there are a number of bugs, both documented and undocumented. If you think you’ve found a new bug, please report it at:  
[https\://git.project-rk.com/prk/issues/issues/new/choose](https://git.project-rk.com/prk/issues/issues/new/choose)

# What is patch 18.4? {#what-is-patch-18.4?}

PRK is running on patch version 18.4. To veteran players, this patch came before the 18.7 ‘rebalance’. As such, there are significant differences compared to the live version. Here are the major differences:

* General  
  * No Arete. You are given the choice to start in the backyards, in Jobe, or on ICC Shuttleport Island (AKA Noob Island)  
  * ICC is no longer a central starting hub. When exiting noob island, you start at your side’s respective city  
  * Whompah to enter Jobe is in Borealis (near Smuggler’s Den Exit), Rome Green, and Old Athens  
  * No Illegally modified OFAB weapon drops from Subway  
  * TotW-access NPC Windcaller Karrec can be found beside the Newland Desert whompahs, and accepts 1k credits to allow you to use the TotW portal. There’s also a Windcaller in Rome Green  
  * SoM-access NPC Zyvania Bagh is in Newland City  
  * No combined HP+NP stims, or HP+NP rechargers. Limited treatment laboratory, nano rechargers, and HP or NP stims only. In SL, you need to use coils to heal up  
  * Nano Expertises are available. Generic composite nanos are slightly different. Buff durations in general are shorter than on live  
  * No Reck

* Profession specific  
  * Adventurer  
    * No leet/cat/lizard aura. Only wolf auras exist  
    * No AAD wolf special (No Hide of the Wolf line)  
    * Morphs no longer scale with level  
  * Agent  
    * Massive \-2k, \-1.5k, or \-750 Nano C Init to all FPs  
    * Concentration nano lasts shorter, and has a longer cooldown. Tip: Re-cast your concentration right before the first one ends to extend its duration  
    * No permanent critical buff line (except 4% from TTS). Instead sureshot/trueshot are short critical buffs with cooldown  
  * Bureaucrat  
    * No wasteful/inefficient arms movement/nanobot control. Instead, there are red tape initiative debuffs  
  * Doctor  
    * CH has 8s global recharge, with no line cooldown  
    * Initiative debuffs are separated into a break-on-hit line, and a non-break-on-hit line  
    * LE/RR/EMR don’t heal for as much  
  * Enforcer  
    * No long-term mongo HP buff. Instead, mongo taunts give temporary max health  
    * Rage lasts shorter, and applies a DoT on you. Using rage in SL really hurts  
  * Engineer  
    * Mechdogs are currently not available  
    * Blinds cannot be ‘stuck’ onto a mob with high hits/second, due to much faster server tick rate  
    * Higher reflect auras normally available only in gardens cannot be accessed  
  * Fixer  
    * GA cannot be used in SL  
  * Keeper  
    * HP/NP auras no longer scale with BM  
  * Martial Artist  
    * No Zazen stance  
  * Meta Physicist  
    * Summon pet nanos are no longer condensed into tiers. You need to buy a new nano every time you want a higher level pet  
    * Creation weapons are no longer uber buffed  
    * Cold nukes don’t do additional damage if mind nuke debuff is running on target  
    * NSD has no line cooldown  
  * Nanotechnician  
    * Grid armor nukes are back\!  
    * Blinds now blind people\!  
    * Slight changes to NS duration and recharges  
  * Shade  
  * Soldier  
    * One More Hit Healing is back\! (But no more Don’t Fear the Reaper or Adrenaline Rush)  
  * Trader  
    * Drains have a 6s global recharge

# Tutorial and Noob Island {#tutorial-and-noob-island}

Upon starting a character, you’ll appear in the welcome hub. Here, there are 3 options to choose where you start from:

1. ICC Shuttleport Island (AKA Noob Island): Run straight down the welcome hub, proceed to enter the tunnel. Highly recommended. Even keepers/shades can enter Noob Island on PRK  
2. Jobe: In the welcome hub, go straight down then keep right. On the far end of the room, use the teleport on the right side to start in Jobe Backyard  
3. Backyards: Talk to the Pioneer Historian right before Jobe tunnel

Checklist for noob island:

* Full AOU guide [here](https://www.ao-universe.com/guides/nostalgia/guides/nostalgic-guide---icc-shuttleport-island)  
* Shiny Band mission from ICC Bio-Inspector (at tunnel entrance, west of Brandon Thorn)  
* Backpack mission from Adri Afeli (he’s at the docks, near tunnel exit, bottom floor, northern part of the Island). The mission requires you to kill droids to get the backpack  
* Kodaik Velocity nano/vehicle is available from Antonio Stacklund when you first speak to him  
* Farm robots for [robot shoulderpad parts](https://www.ao-universe.com/guides/classic-ao/quests-guides-3/shoulderpads-quests) if you want to. Cross-wired Junkbots drops it often  
* Farm Cargo droids/Waste collector robots for Melted Circuit Board to sell for credits. Jewelry from dyna bosses also sell for a lot  
* Get a range meter. You can either complete the ICC Bio-Inspector’s “Find the Leaders” mission (not recommended during peak periods), or kill robots at the dock for an Optical Enhancer & Power Supply. Use Antonio’s adaptation factory on both the Optical Enhancer & Power Supply, then combine the results.  
* Manager Travis Molen grants missions:  
  * Get shoulderpads **x2**. Unicorn mission \= Omni side pads. Medic/Surgeon mission \= Clan side pads. Or you can buy them from your respective side’s equipment vendor  
  * Get full set of newcomer’s armor. 5 missions to grant full newcomer’s. In PRK, you need to upgrade the armor with omni or clan badges in order to level them up to its QL15 cap.  
* [Upgrade your weapons](https://www.ao-universe.com/guides/nostalgia/guides/nostalgic-guide---icc-shuttleport-island#toc15). Antonio’s adaptation factory or screwdrivers can be bought from Antonio  
* Buy your nanoprogram container from the booth beside Antonio  
* Leave only at L9+. Grind robots at the dock if you have to.

# How to Make Credits {#how-to-make-credits}

Earning your keep is one of the main challenges in PRK. Here are some tried and tested methods for making money:

1. **L1-9**: Farm cargo droids/waste collectors for their Melted Circuit Boards. Dynas also drop 3-4 pieces of jewelry that sell for a lot. Don’t bother earning more credits than needed to buy Noob Isle phats \- earning on the mainland is significantly faster  
2. **L10**: If you collected all 8 robot shoulderpad parts from noob isle, turning in the [mission](https://www.ao-universe.com/guides/classic-ao/quests-guides-3/shoulderpads-quests) on the mainland gives 20k credits. If you’re a lowbie Omni, you can get to Alvin by taking the whompah to Omni-Trade, exiting west, then taking the ferry to Harry’s (look for the terminal to right click)  
3. **L10-25**: If you’re Clan/Neutral, talk to Levon Karubian right outside the Borealis Subway and get his quest. Head into Camelot Castle in Avalon via the whompah. Inside, you will need to go to the top edge of the ramp, [crawl and r-mouse wiggle to get out from underneath the stairs](https://www.youtube.com/watch?v=-bvLlbl3sb0&t=1885s). Then, head up the spiral staircase in the first room and run until you can target Sir Bedivere for 10k credits. This quest is repeatable.  
4. **L10-25**: For Omnis, there are L1-15 Uncle Pumpkin Heads branching out from the South-East, South, and North-West of Borealis. They have a \~20% chance to drop a ‘Mr. Zombie Squeaky’ or ‘The Final Respite **\- Fixture**’ that sell for 10-15k credits each. Nanosprays also sell for 100-150 credits each. Stick to killing \<L10 UPHs if the higher ones are too tough for you  
5. **L20-220**: Missions are out and at L125+, award significantly more credits than on live. Do note that the mission objective can also be hidden in small rooms on PRK unlike live, so this makes it a bit harder. Avoid rolling missions that are in the same city you are rolling in as they generally give less credits. Here are some rolling route suggestions:  
   1. QL 10-49: Newland City to Borealis, or Borealis to Last Ditch  
   2. QL 50-125: Hope to Last Ditch or Newland City, or Newland City to Omni-Trade (if Omni)   
   3. QL 125+: Newland City to Broken Shores   
6. **L20-100**: Pocket boss patterns drop from SL dyna bosses and sell for a decent sum. Certain SL mobs also drop pearls for selling to the shop. Cutting the pearl first greatly improves its sell value  
7. **L30-50**: Red Berry Wine from TotW can be turned in to Dante Karral in [NLC’s Neuters R’ Us](https://www.ao-universe.com/guides/classic-ao/encounter-guides-3/low-level-encounter/temple-of-the-three-winds) for 25k credits. Caska the Faithful in DoT’s room drops the wine, as well as all windcallers  
8. **L60-100**: Do [this questline](https://www.ao-universe.com/guides/shadowlands/quests-guides-2/elysium/one-who-has-taken-vow-of-truth) in Elysium. Different parts will net you anywhere between 200k and 1mil. If you’re trying to push for a high level, save the questline and do it at L149 instead (with XP disabled)

# .mishroll command {#.mishroll-command}

Before rolling a mission, you can use the mishroll command to force the generated missions to reward you a rollable item of your choosing upon completion, at a high credit cost. Here is how to use the commands, and the associated caveats:

* Video if reading is hard: [https\://youtu.be/mbIkVP-r\_Po?si=Zgjy9aFWnVcSUqb8\&t=131](https://youtu.be/mbIkVP-r_Po?si=Zgjy9aFWnVcSUqb8&t=131)  
* Get to any mission terminal. Type in “.mishroll *ITEMID*”  
  * *ITEMID* can be determined by searching up a relevant database such as [PRK TinkeringIdiot](https://prk.tinkeringidiot.com/items). Check the final number in the URL for the *ITEMID.* If rolling for nanocrystals, remember to find the *ITEMID* for the nanocrystal item and not the actual nanoprogram itself.  
  * For example, “.mishroll 125456” will roll you a [concrete cushion](https://prk.tinkeringidiot.com/items/125456), with a quality level at the level of the mission you are rolling at  
  * To ensure you’ll roll the correct QL you desire, before you use .mishroll, roll a normal set of missions and check their QL first. Don’t roll the wrong QL\!  
* Once you have typed in “.mishroll *ITEMID*”, click the “Request Missions” button ONCE. Then choose 1 mission, without clicking “Request Missions” again. If you “Request Missions” again, you will be charged double\!  
* **IMMEDIATELY AFTER ACCEPTING, TYPE IN “.mishroll clear”\!\!\!** This is EXTREMELY important if you don’t want to lose credits in the future  
* Using .mishroll is very costly. The cost to click “Request Missions” will be the value of the item you specified x10, with the cost reducing to x3 at 1500 B\&E skill. This can go up to \>10 million credits per roll

# New Weapons {#new-weapons}

## **\-000 weapons guide**

* Weapon data fragments drop from mobs in dungeons. Humanoids in Subway, or cultists in TotW  
* There are booths at the southern end of the ICC hub that you can trade for base \-000 weapons (1 fragment cost), and their relevant upgrades (5 fragments for each upgrade)  
* Follow [this guide](https://www.ao-universe.com/guides/classic-ao/tradeskill-guides-6/weapon-4/the--000-weapon-upgrades) to upgrade. Weapon smithing requirements for upgrading are halved on PRK compared to live  
* QLs of weapons available in QL 15, 25, 50, 75, 100

## **Melee Energy**

Prototype Energy Katana

* Drops from: Integrated Emissary (Mob before Vergil in Subway)  
* Requirements  
  * Melee Ener. 151  
  * Fast Attack 91  
  * Dimach 71  
* Damage: 40-95 (15)  
* Base Speed: 1.5/1.5  
* Novelty effect: None

B-19 Modified Breathing Space \- Vacuum Creator

* Drops from: Reverend Hyuan (right after GoT, in TotW)  
* Requirements  
  * Melee Ener. 305  
  * Fast Attack 137  
  * Sneak Attack 137  
  * Dimach 101  
  * (Multi Melee 196\)  
* Damage: 55-162 (30)  
* Base Speed: 1.2/1.2  
* Novelty effect: Suffocation \- 10% proc chance to apply a DoT. 50 dmg/3s, 5 hits

Perfected Immortal Katana

* Drops from: Drops from Commander Jocasta (in Cyborg Barracks)  
* Requirements  
  * Melee Ener. 750  
  * Fast Attack 400  
  * Brawling 350  
  * Dimach 250  
* Damage: 95-475 (65)  
* Base Speed: 0.8/0.8  
* Novelty effect: Fast base speed, 4% XP bonus, 10 sense

## **Ranged Energy**

Overcharged Nova Flow \- Mk IV

* Drops from: Eumenidies. He’s placed in the spider cave in Subway  
* Requirements  
  * Ranged Energy 151  
  * Burst 96  
* Damage: 38-90 (35)  
* Base Speed: 1.5/1.5  
* Novelty effect: None

Khalum’s Reliance

* Drops from: Khalum (duh)  
* Requirements  
  * Ranged Energy 403  
  * Burst 171  
  * Full Auto 206  
* Damage: 103-254 (173)  
* Base Speed: 2.3/2.0  
* Novelty effect: Body dev \+25

Ionization Cannon

* Drops from: Found to drop on TIM (in Foremans)  
* Requirements  
  * Ranged Energy 751  
  * Burst 451  
* Damage: 85-520 (35)  
* Base Speed: 2.5/1.5  
* Novelty effect: 5% proc chance to cast [Contained Plasma Sphere](https://auno.org/ao/db.php?id=45237)

## **MG/SMG**

Beta Ejector

* Drops from: Drops from Acorash-type Figment of Imagination (in SoM)  
* Requirements  
  * MG/SMG 201  
  * Burst 151  
  * (Multi Ranged 160\)  
* Damage: 15-100 (75)  
* Base Speed: 1.25/1.25  
* Novelty effect: None

Fusion Ejector

* Drops from: Combination of Beta Ejector & Gamma Ejector  
* Requirements  
  * MG/SMG 718  
  * Burst 527  
  * Fling Shot 351  
* Damage: 95-325 (75)  
* Base Speed: 1.25/1.25  
* Novelty effect: 2% Healing Efficiency. 2-handed

## **Rifle**

Shadowfade Rifle

* Drops from: Reverend Dashell (Eastern side of Uklesh room in TotW)  
* Requirements  
  * Rifle 321  
  * Fling Shot 151  
  * Aimed Shot 176  
* Damage: 83-171 (50)  
* Base Speed: 1.5/1.5  
* Novelty effect: Blinded by Faith \- 10% proc chance to blind for \-25 AAO for 10s

## **Shotgun**

Cries from the Aether

* Drops from: Any female cultist wielding a shotgun (who can heal), in TotW  
* Requirements  
  * Shotgun 321  
  * Fling Shot 157  
* Damage: 79-193 (50)  
* Base Speed: 1.5/1  
* Novelty effect: Healing efficiency \+2%. Max nano \+100

## **Bow**

Bow of Forsaken Reveries

* Drops from: Jealousy in SoM  
* Requirements  
  * Bow 321  
  * Fling Shot 151  
  * Aimed Shot 151  
* Damage: 80-173 (15)  
* Base Speed: 1.3/1.7  
* Novelty effect: Unspeakable horrors \- 10% proc chance to a 83-154 cold nuke. Allows Bow special attack arrows to be used (like any other bow). Uses ranged weapon init\!

## **Pistol**

Arm of the Disciple

* Drops from: Any male nanomage cultist wielding a pistol (who can nuke), in TotW  
* Requirements  
  * Pistol 301  
  * Fling Shot 151  
  * Burst 201  
  * (Multi Ranged 203\)  
* Damage: 49-131 (92)  
* Base Speed: 1.7/1.7  
* Novelty effect: None

## **2hB**

Absolution Hammer

* Drops from: Any atrox cultist wielding a 2hB hammer (who can mongo/challenger), in TotW  
* Requirements  
  * 2hB 301  
  * Brawl 151  
  * Dimach 101  
* Damage: 101-242 (37)  
* Base Speed: 2.1/2.1  
* Novelty effect: Max health \+40

## **Piercing**

Omni-Med Scalpel

* Drops from: Research Technicians after final golf ball (in Foremans)  
* Requirements  
  * Piercing 701  
  * Fast Attack 351  
  * Sneak Attack 351  
  * Dimach 201  
  * (Mult Melee 500\)  
* Damage: 75-325 (150)  
* Base Speed: 1/1  
* Novelty effect: Health drain 2-5 points per hit

# New Items {#new-items}

## **UTILITY**

Sentient Targeting Goggles

* Requirements:  
  * Pharma Tech from 150  
  * Comp. Liter from 150  
* Location: Hud2  
* Modifier:  
  * \+15% CriticalIncrease  
  * \+10 Shotgun  
  * \+10 Rifle  
  * \+5 Aimed Shot  
  * \+5 Fling Shot  
  * \-4000 All other weapon skills and specials

How to craft hints:

* Find a “ Tattered copy of 'Wetware' ” (drops from neural burnouts, melded patterns in Subway)  
* Use Auno to narrow down item possibilities for tradeskilling and combining  
* All items needed to craft the goggles can be bought from the tradeskill department in Fair Trade  
* Full recipe from footl3s’ website if you give up (Thanks footle3s AKA gumeater\!):  
  [https\://aowp.vercel.app/guides/Sentient%20Targeting%20Goggles](https://aowp.vercel.app/guides/Sentient%20Targeting%20Goggles)

## **BOW SPECIAL ATTACK**

Tradeskilled using ethers from SoM. Hint: consider how [bow special arrows](https://www.ao-universe.com/guides/classic-ao/tradeskill-guides-6/weapon-4/special-arrows) are normally made  
Requires bow to be equipped, 171 Bow Spc Att requirement  
Full recipe if you give up: [https\://aowp.vercel.app/guides/Steps%20of%20Madness%20Special%20Arrows](https://aowp.vercel.app/guides/Steps%20of%20Madness%20Special%20Arrows)

Engulfing Void

* Ingredient: Darkness Ether  
* Effect: \-40 AAO for 15s  
* Cooldown: 90s

Fury’s Blaze

* Ingredient: Burning Ether  
* Effect: AOE 20m, 43-79 fire DoT every 3s, 3 hits  
* Cooldown: 75s

Agoraphobia

* Ingredient: Spacial Ether  
* Effect: 7s root  
* Cooldown: 90s

Undertow

* Ingredient: Tidal Ether  
* Effect: Drain 25 HP/NP from target every 1s, 8 hits  
* Cooldown: 75s

Arachnophobia

* Ingredient: Arachnid Ether  
* Effect: DoT, 50 dmg/3s, 5 hits. 25% chance to fear for 3s on each tick  
* Cooldown: 90s

## **BUFF PILLS**

A new NPC, Derek Pofier, stands outside the Borealis Fair Trade and sells buff pills unique to PRK. These buff pills come ‘empty’ at first, and require a player capable of casting the buff (and who has the buff nanoprogram uploaded) to right-click it in order to ‘fill’ the pills with the appropriate buff. A filled pill has 3 charges, is unique, and will dispense the buff on you if you consume it. They will terminate immediately upon entering combat or taking damage. Each empty pill stack (of 3\) costs 100k credits each, and the following types of buff pills are available:

* Feline Grace  
* Enhanced Senses  
* Superior First Aid  
* Iron Circle  
* Essence of Behemoth  
* Prodigious Strength  
* Skill Wrangler (Premium)  
* Neuronal Stimulator

Ensure you have enough NCU first before using any pill, or you will waste a charge\!

## **PHAT SOCIALS**

Integrated Trenchcoat

* Drops from: Integrated Emissary (Mob before Vergil in Subway). Extremely low drop chance  
* Requirements: None  
* Novelty Effect: Mad Drip

# New Quests {#new-quests}

Welcoming Cultist

* Outside of TotW  
* Gives 3 missions, to kill all major bosses in each wing of TotW  
* Reward:  
  * 1x DMxp and tokens per mission completion. Also 2h long composite nanos  
  * After completing all 3 missions, talk to the cultist again. Receive a Hud1 item to grant TotW mob aggro immunity (Currently, part of this questline may be bugged)

# List of In-game Commands {#list-of-in-game-commands}

There are a few new commands available in-game that provide additional functionalities. In order of importance:

* An in-game bot exists. Test its functionality by doing “/tell roz help”  
* .bug : Accesses the [Github](https://git.project-rk.com/prk/issues/issues) for you to report bugs  
  * Copy and paste the bytebin URL into the “Report Link” section of the bug report form  
  * Ensure your bug is clearly reproducible, and include the steps to do so in the report. Irreproducible bug reports do not help  
  * Before writing your bug report, check if the bug has already been reported by using the search function on the [Github](https://git.project-rk.com/prk/issues/issues)  
* .stuck : Teleports you to Newland city. 30 minutes cooldown  
* .mishroll : see [this section](#.mishroll-command)  
* .online : Provides a list of everyone currently online, sorted by profession  
  * .online pf : Provides a list of everyone currently online, sorted by where they are  
* .level \# : Shows your teaming range, PvP range, and XP required to level  
* .roll \# : Does an in-game randomized roll from 1 to \#, reporting the results of the roll in vicinity or team  
* .leaderboard : Shows the ranking of the top 20 highest levelled characters on the server

