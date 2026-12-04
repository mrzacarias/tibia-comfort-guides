# King Aslan instanced hunts: sorcerer (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo sorcerer makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a sorcerer and calibrated on one tested hunt (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical sorcerer handles safely: 50: none safe; 100: none safe; 150: 327k (Cyclop Edron); 200: 617k (Ravenous Lava Lurker); 250: 670k (Ravenous Lava Lurker); 300: 733k (Ravenous Lava Lurker); 400: 1.12M (Ancient Scarab); 500: 2.58M (Hero Fortress); 600: 3.07M (Hero Fortress); 800: 3.21M (Hero Fortress); 1000: 3.49M (Hero Fortress).
- **Danger:** a sorcerer has about a third of a knight's health, so most instances are **Hard** (the worst round takes 40% to 80% of your health) or **Deadly** until level 300 or more. They stay in the tables: more levels, protection imbuements or a team make them easier. Danger is cautious for a sorcerer: the tested sorcerer hunted the Hero instance at level 118, where it shows as Deadly. 15.25's Mana Buffer (a hit that would kill you drains mana instead, 10 mana per point of damage) is a last save; the numbers don't count it.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Death Echo (`exevo mort ora`, from level 120) > Avalanche rune. Below 120, Avalanche alone.
  - Eight or more: Hell's Core (`exevo gran mas flam`) first. The numbers give it to the 8-monster pulls only.
  - One monster: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. A Hell's Core cast right after Death Echo does death damage.
  - Healing: `exura` at 90% health, `exura gran` at 70%, `exura vita` at 40%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. Avalanche runes count as supplies (64 gold each).
- **Staff and wand shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a sorcerer's supplies stay far below a knight's in the same instance.
- **Magic Shield (`utamo vita`) is not in the macro or the numbers.**
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 3.4 times slower than a tested sorcerer (two Hero hunts, levels 118 to 147, magic level 83; the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 3.4 times the model's, as far as the respawn allows. The model's fights also last about twice as long per kill as the real ones, so it spent far more supplies per kill than the hunts (126 gold against 48): supplies are cut to 38%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical sorcerer: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 (energy, 18 mana a shot) and no imbuements (as the tested hunt): a Void imbuement's mana leech lowers the supplies. Spell damage uses Canary's formulas (King Aslan runs on Canary); Death Echo, too new for Canary, uses its TibiaWiki base power the same way. No Wheel spell augments. Area spells hit the whole pull.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round: the 90th-percentile pull with every monster's strongest attacks landing in the same 2 seconds, as a share of your health (half boxes against a wall, as the tested hunt: melee in full from at most 5 monsters). **Safe** is up to 40% (the public guides' limit), **Hard** up to 80%, **Deadly** above. It's a cautious number: real rounds rarely line every attack up.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical sorcerer has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit.

- From level 0: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level 118, magic level 83, 9.6 minutes, December 2026 (10.8M XP: about 14 levels gained during it): 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1,643 an hour, **1.83M raw XP an hour** (the kills times TibiaWiki's experience, within 54 points), 82k supplies and 260k healing an hour; the loot was worth 98k at NPC prices (about 610k an hour; the Hunt Analyser said 819k with its own prices). That's 1.6 times the Global drop rates' value: rare crown items swing a 10-minute sample, so the guide keeps King Aslan's 2×. The model before calibration, at 125 (mid-hunt) with magic level 83: 500 kills, 545k raw XP an hour, 127 gold of supplies a kill (the hunt: 50), damage taken 617k an hour after the pace factor (the hunt's healing: 260k). Played in half boxes against a wall, no imbuements, no Magic Shield.
- **Hero Fortress again**, the same sorcerer right after, level ~132 to ~147, 11.8 minutes: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,762 an hour, **1.96M raw XP an hour** (exactly the kills times TibiaWiki's experience), 81k supplies and 298k healing an hour; the loot was worth 161k at NPC prices (about 820k an hour), 2.0 times the Global drop rates' value. The model before calibration, at 140: 503 kills, 125 gold of supplies a kill (the hunt: 46). The two hunts set the 3.4 pace factor and the supplies cut.
- For comparison, a level 235 knight in the same instance made 1,526 kills and 1.70M raw XP an hour, with 234k supplies (the knight guide).

## Levels 50–100

No instance is safe for the typical sorcerer at 50; the least dangerous: Cyclop Edron (72% of your health in the worst round).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Hard (72%) | 248k | 76k | 17k | 59k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Deadly (2113%) | 1.53M | 949k | 450k | 499k | 4.0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Deadly (288%) | 955k | 504k | 159k | 345k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Deadly (99%) | 655k | 0 | 59k | -59k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Deadly (197%) | 592k | 303k | 56k | 247k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Deadly (330%) | 583k | 419k | 42k | 376k | 3.3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Deadly (524%) | 469k | 248k | 215k | 33k | 1.1 | Gazer Spectre 100% |

## Levels 100–150

No instance is safe for the typical sorcerer at 100; the least dangerous: Cyclop Edron (41% of your health in the worst round).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Hard (58%) | 310k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Hard (41%) | 284k | 87k | 0 | 87k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Deadly (1243%) | 2.31M | 1.43M | 235k | 1.20M | 4.0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Deadly (167%) | 1.37M | 722k | 94k | 628k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Deadly (308%) | 1.10M | 581k | 134k | 447k | 1.1 | Gazer Spectre 100% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Deadly (191%) | 726k | 521k | 15k | 506k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Deadly (121%) | 717k | 367k | 27k | 340k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Best safe XP: Cyclop Edron (327k). Best safe profit: Cyclop Edron (100k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (29%) | 327k | 100k | 0 | 100k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Hard (41%) | 475k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (652%) | 2.58M | 1.39M | 276k | 1.12M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (540%) | 2.05M | 1.54M | 194k | 1.34M | 2.9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (1010%) | 1.83M | 553k | 461k | 92k | 2.7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Deadly (189%) | 750k | 324k | 48k | 276k | 2.7 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 200–250

Best safe XP: Ravenous Lava Lurker (617k). Best safe profit: Cyclop Edron (137k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (31%) | 617k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (40%) | 475k | 145k | 7k | 137k | 2.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (75%) | 976k | 500k | 24k | 477k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (491%) | 2.95M | 1.59M | 248k | 1.34M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (418%) | 2.35M | 1.76M | 178k | 1.58M | 2.9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (782%) | 2.15M | 647k | 358k | 289k | 2.7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Deadly (155%) | 1.11M | 478k | 68k | 410k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 250–300

Best safe XP: Ravenous Lava Lurker (670k). Best safe profit: Cyclop Edron (153k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (26%) | 670k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (39%) | 514k | 157k | 7k | 150k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (74%) | 2.19M | 1.16M | 69k | 1.09M | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (61%) | 1.01M | 517k | 19k | 498k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (908%) | 5.91M | 2.36M | 736k | 1.62M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (443%) | 3.96M | 1.96M | 301k | 1.66M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (334%) | 3.24M | 1.61M | 213k | 1.40M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (402%) | 2.62M | 1.33M | 552k | 774k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (629%) | 2.25M | 1.37M | 136k | 1.24M | 2.8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (177%) | 2.10M | 887k | 109k | 778k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Deadly (81%) | 2.06M | 1.61M | 82k | 1.52M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (282%) | 2.02M | 1.32M | 181k | 1.13M | 2.0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (241%) | 2.00M | 676k | 127k | 548k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (452%) | 1.73M | 1.10M | 125k | 977k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (516%) | 1.62M | 725k | 170k | 556k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (242%) | 1.53M | 733k | 126k | 606k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (415%) | 1.34M | 615k | 125k | 489k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (346%) | 519k | 310k | 261k | 49k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 300–350

Best safe XP: Ravenous Lava Lurker (733k). Best safe profit: Cyclop Edron (155k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (22%) | 733k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (33%) | 515k | 157k | 6k | 152k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (71%) | 2.53M | 1.33M | 59k | 1.28M | 4.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (69%) | 2.09M | 1.62M | 80k | 1.54M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (68%) | 1.03M | 742k | 8k | 734k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (52%) | 1.01M | 520k | 18k | 502k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (767%) | 6.18M | 2.47M | 704k | 1.76M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (374%) | 4.12M | 2.04M | 292k | 1.75M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (282%) | 3.32M | 1.65M | 204k | 1.44M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (339%) | 2.71M | 1.37M | 505k | 864k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (248%) | 2.58M | 1.68M | 193k | 1.48M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (532%) | 2.37M | 1.44M | 132k | 1.31M | 2.8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (149%) | 2.21M | 934k | 107k | 827k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (203%) | 2.11M | 712k | 124k | 587k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (382%) | 1.79M | 1.14M | 125k | 1.02M | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (435%) | 1.70M | 763k | 165k | 598k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (204%) | 1.57M | 755k | 120k | 635k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (350%) | 1.40M | 642k | 121k | 521k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (293%) | 554k | 331k | 254k | 78k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 350–400

Best safe XP: Ancient Scarab (1.05M). Best safe profit: Ancient Scarab (510k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (39%) | 1.05M | 539k | 29k | 510k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (19%) | 764k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (28%) | 584k | 178k | 9k | 169k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (63%) | 2.79M | 1.47M | 85k | 1.38M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (59%) | 2.21M | 1.72M | 84k | 1.63M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (59%) | 1.13M | 809k | 12k | 796k | 3.3 | Stonerefiner 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (663%) | 6.42M | 2.56M | 673k | 1.89M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (324%) | 4.36M | 2.16M | 288k | 1.87M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (244%) | 3.53M | 1.75M | 205k | 1.55M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (294%) | 2.88M | 1.46M | 492k | 964k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (215%) | 2.77M | 1.80M | 193k | 1.61M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (460%) | 2.50M | 1.52M | 130k | 1.39M | 2.8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (129%) | 2.31M | 974k | 106k | 868k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (176%) | 2.22M | 747k | 122k | 625k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (330%) | 1.95M | 1.24M | 127k | 1.12M | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (377%) | 1.78M | 799k | 161k | 638k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (177%) | 1.66M | 798k | 118k | 679k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (303%) | 1.46M | 673k | 118k | 554k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (253%) | 588k | 352k | 247k | 105k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 400–450

Best safe XP: Ancient Scarab (1.12M). Best safe profit: Ancient Scarab (550k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (40%) | 1.12M | 572k | 22k | 550k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (17%) | 817k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (56%) | 2.82M | 1.49M | 82k | 1.41M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (52%) | 2.28M | 1.77M | 83k | 1.69M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (52%) | 1.13M | 809k | 12k | 797k | 3.3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (294%) | 4.71M | 2.25M | 235k | 2.01M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (333%) | 4.31M | 2.16M | 207k | 1.96M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (366%) | 3.39M | 2.01M | 271k | 1.74M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (453%) | 2.88M | 1.64M | 629k | 1.02M | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (334%) | 2.65M | 1.60M | 252k | 1.35M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (304%) | 2.22M | 1.28M | 159k | 1.12M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (469%) | 2.16M | 1.33M | 181k | 1.15M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (183%) | 1.83M | 1.25M | 156k | 1.10M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (203%) | 1.73M | 967k | 129k | 838k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (203%) | 1.46M | 958k | 134k | 824k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (133%) | 1.41M | 852k | 87k | 764k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (255%) | 378k | 228k | 98k | 130k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Ancient Scarab (1.13M). Best safe profit: Ancient Scarab (556k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (50%) | 2.92M | 1.54M | 80k | 1.46M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (47%) | 2.28M | 1.77M | 81k | 1.69M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (79%) | 1.91M | 1.01M | 74k | 935k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (73%) | 1.28M | 553k | 58k | 495k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 517k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (46%) | 1.20M | 862k | 13k | 849k | 3.3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (263%) | 4.88M | 2.33M | 229k | 2.10M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (297%) | 4.47M | 2.24M | 202k | 2.04M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (327%) | 3.50M | 2.08M | 263k | 1.82M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (405%) | 3.01M | 1.72M | 596k | 1.12M | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (299%) | 2.76M | 1.67M | 246k | 1.42M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (272%) | 2.30M | 1.33M | 154k | 1.17M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (419%) | 2.25M | 1.38M | 176k | 1.21M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (164%) | 1.90M | 1.30M | 153k | 1.15M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (181%) | 1.80M | 1.00M | 125k | 879k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (182%) | 1.52M | 996k | 130k | 867k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (118%) | 1.48M | 893k | 85k | 808k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (228%) | 379k | 228k | 94k | 134k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Hero Fortress (2.58M). Best safe profit: Hero Fortress (1.30M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (38%) | 2.58M | 1.36M | 62k | 1.30M | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (37%) | 1.70M | 1.32M | 31k | 1.29M | 1.4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (72%) | 2.06M | 1.09M | 75k | 1.01M | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (66%) | 1.31M | 565k | 55k | 510k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 540k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (42%) | 1.20M | 862k | 12k | 849k | 3.3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (238%) | 5.07M | 2.42M | 224k | 2.19M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (269%) | 4.60M | 2.31M | 196k | 2.11M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (296%) | 3.61M | 2.14M | 254k | 1.89M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (366%) | 3.13M | 1.79M | 561k | 1.23M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (270%) | 2.85M | 1.72M | 240k | 1.48M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (245%) | 2.38M | 1.37M | 149k | 1.22M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (379%) | 2.33M | 1.43M | 171k | 1.26M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (148%) | 1.98M | 1.35M | 149k | 1.20M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (164%) | 1.87M | 1.04M | 122k | 921k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (164%) | 1.58M | 1.04M | 127k | 909k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (107%) | 1.54M | 929k | 82k | 847k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (206%) | 380k | 229k | 91k | 138k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Hero Fortress (2.88M). Best safe profit: Iksupan (1.91M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (40%) | 2.88M | 1.52M | 53k | 1.47M | 4.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (38%) | 2.54M | 1.98M | 71k | 1.91M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Safe (38%) | 1.20M | 862k | 12k | 849k | 3.3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (65%) | 2.06M | 1.09M | 70k | 1.02M | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (60%) | 1.34M | 578k | 53k | 525k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 588k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (217%) | 5.22M | 2.49M | 219k | 2.27M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (245%) | 4.79M | 2.40M | 192k | 2.21M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (270%) | 3.71M | 2.20M | 246k | 1.95M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (334%) | 3.25M | 1.86M | 526k | 1.33M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (246%) | 2.96M | 1.79M | 235k | 1.55M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (224%) | 2.48M | 1.43M | 146k | 1.28M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (346%) | 2.41M | 1.48M | 166k | 1.32M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (135%) | 2.02M | 1.38M | 144k | 1.24M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (149%) | 1.93M | 1.07M | 118k | 957k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (150%) | 1.63M | 1.07M | 123k | 946k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (98%) | 1.62M | 976k | 81k | 895k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (188%) | 380k | 229k | 87k | 142k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Hero Fortress (3.07M). Best safe profit: Iksupan (1.91M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (38%) | 3.07M | 1.62M | 69k | 1.55M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (35%) | 2.54M | 1.98M | 69k | 1.91M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (77%) | 2.76M | 1.17M | 96k | 1.07M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (60%) | 2.07M | 1.09M | 65k | 1.03M | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (55%) | 1.35M | 584k | 51k | 533k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 589k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (199%) | 5.32M | 2.53M | 214k | 2.32M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (226%) | 4.87M | 2.44M | 188k | 2.26M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (248%) | 3.80M | 2.25M | 241k | 2.01M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (328%) | 3.41M | 2.10M | 240k | 1.86M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (307%) | 3.36M | 1.92M | 502k | 1.42M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (227%) | 3.03M | 1.83M | 230k | 1.60M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (206%) | 2.54M | 1.46M | 142k | 1.32M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (124%) | 2.07M | 1.41M | 141k | 1.27M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (137%) | 1.98M | 1.10M | 116k | 989k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (138%) | 1.68M | 1.10M | 120k | 979k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (90%) | 1.67M | 1.01M | 79k | 928k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (173%) | 381k | 229k | 85k | 144k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Hero Fortress (3.10M). Best safe profit: Iksupan (1.91M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (35%) | 3.10M | 1.63M | 68k | 1.57M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (33%) | 2.54M | 1.98M | 69k | 1.91M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (71%) | 2.79M | 1.18M | 93k | 1.09M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (56%) | 2.24M | 1.18M | 67k | 1.12M | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (51%) | 1.37M | 592k | 48k | 543k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 590k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (185%) | 5.50M | 2.62M | 211k | 2.41M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (209%) | 4.96M | 2.49M | 184k | 2.31M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (230%) | 3.89M | 2.31M | 236k | 2.07M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (304%) | 3.49M | 2.15M | 236k | 1.91M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (284%) | 3.45M | 1.97M | 472k | 1.50M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (210%) | 3.12M | 1.88M | 227k | 1.66M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (191%) | 2.61M | 1.50M | 139k | 1.36M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (115%) | 2.14M | 1.46M | 141k | 1.32M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (127%) | 2.06M | 1.15M | 115k | 1.03M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (127%) | 1.72M | 1.13M | 117k | 1.01M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (83%) | 1.71M | 1.04M | 77k | 959k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (160%) | 381k | 230k | 83k | 146k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Hero Fortress (3.17M). Best safe profit: Iksupan (2.14M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (33%) | 3.17M | 1.67M | 68k | 1.60M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (38%) | 2.83M | 2.21M | 64k | 2.14M | 2.6 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (66%) | 2.81M | 1.19M | 90k | 1.10M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (52%) | 2.24M | 1.18M | 63k | 1.12M | 1.1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (77%) | 1.79M | 1.08M | 75k | 1.00M | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (47%) | 1.39M | 599k | 47k | 552k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 595k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (172%) | 5.61M | 2.68M | 206k | 2.47M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (194%) | 5.15M | 2.58M | 180k | 2.40M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (214%) | 3.97M | 2.35M | 229k | 2.13M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (265%) | 3.58M | 2.05M | 444k | 1.60M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (283%) | 3.58M | 2.20M | 229k | 1.97M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (195%) | 3.23M | 1.95M | 222k | 1.73M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (177%) | 2.70M | 1.55M | 136k | 1.42M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (107%) | 2.20M | 1.50M | 137k | 1.36M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (118%) | 2.08M | 1.16M | 109k | 1.05M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (119%) | 1.78M | 1.17M | 114k | 1.05M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (149%) | 381k | 230k | 81k | 149k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Hero Fortress (3.19M). Best safe profit: Iksupan (2.23M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (31%) | 3.19M | 1.68M | 66k | 1.62M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | 2.94M | 2.29M | 61k | 2.23M | 2.8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (62%) | 2.88M | 1.22M | 89k | 1.13M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (48%) | 2.25M | 1.19M | 59k | 1.13M | 1.1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (72%) | 1.84M | 1.11M | 74k | 1.04M | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (52%) | 1.57M | 763k | 52k | 711k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (161%) | 5.78M | 2.75M | 202k | 2.55M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (182%) | 5.21M | 2.61M | 176k | 2.44M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (200%) | 4.08M | 2.42M | 225k | 2.19M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (247%) | 3.66M | 2.09M | 412k | 1.68M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (264%) | 3.65M | 2.25M | 224k | 2.02M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (183%) | 3.30M | 2.00M | 218k | 1.78M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (166%) | 2.77M | 1.60M | 134k | 1.46M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (100%) | 2.26M | 1.54M | 134k | 1.40M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (111%) | 2.16M | 1.21M | 109k | 1.10M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (111%) | 1.83M | 1.20M | 113k | 1.09M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (139%) | 382k | 230k | 79k | 151k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Hero Fortress (3.21M). Best safe profit: Iksupan (2.26M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (29%) | 3.21M | 1.69M | 65k | 1.63M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (36%) | 2.97M | 2.32M | 58k | 2.26M | 2.8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (58%) | 3.00M | 1.27M | 87k | 1.18M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (80%) | 2.91M | 980k | 98k | 882k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (46%) | 2.46M | 1.30M | 62k | 1.24M | 1.1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (531%) | 8.23M | 5.23M | 1.74M | 3.48M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (739%) | 6.57M | 5.22M | 2.35M | 2.87M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (469%) | 5.93M | 3.63M | 970k | 2.66M | 4.2 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (540%) | 4.65M | 2.56M | 2.21M | 353k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 406k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (802%) | 4.51M | 3.05M | 1.43M | 1.62M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (510%) | 3.92M | 2.29M | 760k | 1.53M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (552%) | 3.45M | 1.75M | 1.64M | 108k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 214k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (495%) | 2.22M | 1.40M | 798k | 601k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (259%) | 2.12M | 342k | 189k | 153k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (662%) | 1.70M | 907k | 1.13M | -224k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Hero Fortress (3.22M). Best safe profit: Iksupan (2.31M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (27%) | 3.22M | 1.70M | 64k | 1.63M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (40%) | 3.04M | 2.37M | 85k | 2.28M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 2.31M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (55%) | 3.02M | 1.28M | 85k | 1.19M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (75%) | 2.91M | 982k | 95k | 888k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (43%) | 2.46M | 1.30M | 59k | 1.24M | 1.1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (501%) | 8.39M | 5.33M | 1.71M | 3.62M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (697%) | 6.73M | 5.35M | 2.32M | 3.03M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (443%) | 6.47M | 3.96M | 1.03M | 2.93M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (509%) | 4.77M | 2.63M | 2.18M | 445k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (756%) | 4.62M | 3.12M | 1.41M | 1.72M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (481%) | 4.02M | 2.34M | 738k | 1.60M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (521%) | 3.53M | 1.79M | 1.61M | 180k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 253k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (466%) | 2.28M | 1.44M | 781k | 657k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (244%) | 2.17M | 351k | 186k | 165k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (624%) | 1.74M | 930k | 1.11M | -181k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Hero Fortress (3.48M). Best safe profit: Iksupan (2.50M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (26%) | 3.48M | 1.83M | 70k | 1.76M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (38%) | 3.29M | 2.56M | 63k | 2.50M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (52%) | 3.19M | 1.35M | 88k | 1.26M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (71%) | 3.09M | 1.04M | 98k | 943k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (41%) | 2.51M | 1.33M | 59k | 1.27M | 1.1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (474%) | 8.72M | 5.53M | 1.73M | 3.80M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (659%) | 6.95M | 5.53M | 2.32M | 3.21M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (419%) | 6.69M | 4.09M | 1.02M | 3.07M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (481%) | 4.89M | 2.69M | 2.16M | 533k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (715%) | 4.75M | 3.21M | 1.39M | 1.82M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (454%) | 4.14M | 2.42M | 732k | 1.68M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (492%) | 3.63M | 1.84M | 1.60M | 245k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 292k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (441%) | 2.33M | 1.47M | 757k | 712k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (231%) | 2.24M | 361k | 184k | 178k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (590%) | 1.79M | 953k | 1.09M | -139k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Hero Fortress (3.49M). Best safe profit: Iksupan (2.50M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (24%) | 3.49M | 1.84M | 69k | 1.77M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (36%) | 3.29M | 2.56M | 62k | 2.50M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Safe (38%) | 2.51M | 1.33M | 56k | 1.27M | 1.1 | Gazer Spectre 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (49%) | 3.20M | 1.35M | 86k | 1.27M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (67%) | 3.09M | 1.04M | 95k | 946k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (449%) | 8.90M | 5.65M | 1.70M | 3.95M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (625%) | 7.10M | 5.64M | 2.29M | 3.36M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (398%) | 6.84M | 4.18M | 997k | 3.19M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (457%) | 5.04M | 2.78M | 2.15M | 622k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (678%) | 4.87M | 3.29M | 1.37M | 1.92M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (431%) | 4.24M | 2.47M | 711k | 1.76M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (467%) | 3.72M | 1.89M | 1.57M | 315k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (418%) | 2.39M | 1.51M | 741k | 769k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (219%) | 2.29M | 370k | 181k | 189k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (560%) | 1.83M | 978k | 1.07M | -97k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Hero Fortress (3.49M). Best safe profit: Iksupan (2.53M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (23%) | 3.49M | 1.84M | 68k | 1.77M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | 3.33M | 2.60M | 93k | 2.50M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 2.53M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (57%) | 4.43M | 1.87M | 131k | 1.74M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (78%) | 4.06M | 2.64M | 152k | 2.49M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (64%) | 3.19M | 1.07M | 92k | 982k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (427%) | 9.09M | 5.77M | 1.68M | 4.09M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (594%) | 7.25M | 5.77M | 2.25M | 3.51M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (378%) | 7.00M | 4.28M | 973k | 3.31M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (434%) | 5.15M | 2.83M | 2.12M | 714k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (645%) | 4.98M | 3.36M | 1.35M | 2.01M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (410%) | 4.35M | 2.54M | 695k | 1.84M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (444%) | 3.80M | 1.93M | 1.54M | 386k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (398%) | 2.45M | 1.55M | 721k | 827k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (208%) | 2.33M | 376k | 176k | 200k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (533%) | 1.88M | 999k | 1.05M | -53k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells and the 15.25 vocation changes (Death Echo, stances, wands, Mana Buffer).
- Canary (open-source server): spawns, monster attacks and resistances, spell damage formulas.
- tibiamaps.io for the links.
