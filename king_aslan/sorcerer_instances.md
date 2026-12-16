# King Aslan instanced hunts: sorcerer (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo sorcerer makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a sorcerer and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical sorcerer handles safely: 50: 243k (Cyclop Edron); 100: 1.18M (Ravenous Lava Lurker); 150: 1.72M (Hero Fortress); 200: 1.96M (Hero Fortress); 250: 2.36M (Hero Fortress); 300: 3.00M (Hero Fortress); 400: 3.61M (Gazer Spectre); 500: 4.47M (Summer Court); 600: 6.31M (Summer Court); 800: 8.50M (Winter Court); 1000: 9.47M (Cobra Bastion).
- **Danger:** a sorcerer has about a third of a knight's health, but `exura vita` heals most of it every second, and Danger counts that. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested sorcerer hunted the Hero instance at levels 214 to 225, where it shows as Safe (about 25%). 15.25's Mana Buffer (a hit that would kill you drains mana instead, 10 mana per point of damage) is a last save; the numbers don't count it.
- **Positioning:** the numbers assume at most 4 monsters next to you (a half box against a wall holds 5, a corner box 3). Kiting (walking with the pull behind you) takes less damage than any box: use it where an instance shows as Hard.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Death Echo (`exevo mort ora`, from level 120) > Avalanche rune. Below 120, Avalanche alone.
  - Eight or more: Hell's Core (`exevo gran mas flam`) first. The numbers give it to the 8-monster pulls only.
  - One monster: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. A Hell's Core cast right after Death Echo does death damage.
  - Healing: `exura` at 90% health, `exura gran` at 70%, `exura vita` at 40%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. Avalanche runes count as supplies (64 gold each).
- **Staff and wand shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a sorcerer's supplies stay far below a knight's in the same instance.
- **Magic Shield (`utamo vita`) is not in the macro or the numbers.**
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.7 times slower than a tested sorcerer at levels 214 to 225 (magic level 83, two Hero hunts) and 3.8 times slower at 302 (magic level 91), with the macro casting every 2 seconds, area looting, a dense private instance. The guide uses the average of the two, 3.2: kills, XP, loot and supplies per hour are 3.2 times the model's, as far as the respawn allows, so the numbers read a bit high near 220 and low near 300. The model's fights also last longer per kill than the real ones, so it spent more supplies per kill than the hunts (116 gold against 48 at 216, 94 against 53 at 302): supplies are cut to 49%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical sorcerer: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 (energy, 18 mana a shot) and no imbuements (as the tested hunt). A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP. Spell damage uses Canary's formulas (King Aslan runs on Canary); Death Echo, too new for Canary, uses its TibiaWiki base power the same way. No Wheel spell augments. Area spells hit the whole pull.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura vita`) cast once a second; potions aren't counted, so they're extra margin. Where a third or more of the monsters paralyze you (asuras, furies and more), Danger takes the worst pull instead, one more monster joining it and no heal in between: paralyzed, you can't step back or out of the beams. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical sorcerer has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level 214 to about 218, magic level 83, 9.6 minutes, December 2026: 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1,643 an hour, **1.83M raw XP an hour** (the kills times TibiaWiki's experience, within 54 points), 82k supplies and 260k healing an hour; the loot was worth 98k at NPC prices (about 610k an hour; the Hunt Analyser said 819k with its own prices). That's 1.6 times the Global drop rates' value: rare crown items swing a 10-minute sample, so the guide keeps King Aslan's 2×. The model before calibration, at 216 (mid-hunt) with magic level 83: 640 kills, 698k raw XP an hour, 116 gold of supplies a kill (the hunt: 50). Played in half boxes against a wall, no imbuements, no Magic Shield.
- **Hero Fortress again**, the same sorcerer right after, level ~218 to ~225, 11.8 minutes: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,762 an hour, **1.96M raw XP an hour** (exactly the kills times TibiaWiki's experience), 81k supplies and 298k healing an hour; the loot was worth 161k at NPC prices (about 820k an hour), 2.0 times the Global drop rates' value. The model before calibration, at 221: 643 kills, 115 gold of supplies a kill (the hunt: 46). The two hunts set the level-220 point of the pace and the supplies cut.
- **Hero Fortress at level 302** (magic level 91), December 9, 10.2 minutes, with the tested sorcerer's own macro (Death Echo on 1+, Hell's Core on 4+, Avalanche on 2+): 443 kills (Hero 183, Vicious Squire 164, Renegade Knight 59, Vile Grandmaster 35, Lich 2) = 2,610 an hour, **2.90M raw XP an hour**, 140k supplies (53 a kill) and 334k healing an hour; loot about 1.2M an hour at NPC prices. With Great Fire Wave (`exevo gran flam hur`) on 2+ after Death Echo, 10 minutes: 2,460 kills and 2.76M raw XP an hour, 58 supplies a kill, so it stays out. The model before calibration, at 302: 685 kills an hour and 94 gold of supplies a kill. This hunt sets the level-300 point.
- For comparison, a level 235 knight in the same instance made 1,526 kills and 1.70M raw XP an hour, with 234k supplies (the knight guide).

## Levels 50–100

Best safe XP: Cyclop Edron (243k). Best safe profit: Cyclop Edron (47k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (37%) | 243k | 74k | 27k | 47k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (41%) | 512k | 0 | 60k | -60k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (45%) | 458k | 329k | 38k | 291k | 3.5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (639%) | 1.35M | 838k | 492k | 346k | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (85%) | 747k | 394k | 155k | 239k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (129%) | 491k | 252k | 50k | 202k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (213%) | 367k | 194k | 217k | -23k | 1.1 | Gazer Spectre 100% |

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.18M). Best safe profit: Stonerefiner (393k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (38%) | 1.18M | 0 | 142k | -142k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (23%) | 568k | 408k | 15k | 393k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (20%) | 289k | 88k | 18k | 70k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (52%) | 1.30M | 685k | 120k | 565k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (331%) | 2.00M | 1.24M | 254k | 986k | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (103%) | 860k | 455k | 135k | 320k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (86%) | 628k | 322k | 35k | 286k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Best safe XP: Hero Fortress (1.72M). Best safe profit: Hero Fortress (814k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (37%) | 1.72M | 907k | 93k | 814k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (27%) | 1.30M | 0 | 114k | -114k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (40%) | 781k | 337k | 73k | 264k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 288k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (17%) | 688k | 494k | 18k | 476k | 3.3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (69%) | 1.06M | 561k | 108k | 453k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (61%) | 707k | 362k | 37k | 325k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (182%) | 2.02M | 1.09M | 276k | 815k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (95%) | 1.65M | 1.24M | 195k | 1.04M | 3.1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (258%) | 1.43M | 433k | 465k | -32k | 2.7 | Burster Spectre 100% |

## Levels 200–250

Best safe XP: Hero Fortress (1.96M). Best safe profit: Hero Fortress (951k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (28%) | 1.96M | 1.04M | 85k | 951k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (29%) | 1.06M | 519k | 112k | 407k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 431k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (13%) | 785k | 564k | 29k | 535k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (13%) | 483k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (74%) | 1.88M | 1.41M | 178k | 1.23M | 3.1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (53%) | 1.20M | 636k | 94k | 542k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (45%) | 816k | 418k | 33k | 385k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (126%) | 2.31M | 1.24M | 248k | 996k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (190%) | 1.68M | 506k | 361k | 145k | 2.7 | Burster Spectre 100% |

## Levels 250–300

Best safe XP: Hero Fortress (2.36M). Best safe profit: Iksupan (1.61M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (23%) | 2.36M | 1.24M | 96k | 1.15M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | 2.19M | 1.71M | 125k | 1.58M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 1.61M/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (23%) | 1.31M | 639k | 88k | 551k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (37%) | 965k | 494k | 37k | 457k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (71%) | 2.99M | 1.49M | 250k | 1.24M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (60%) | 2.32M | 1.74M | 200k | 1.54M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (61%) | 1.85M | 624k | 152k | 472k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (43%) | 1.51M | 799k | 105k | 693k | 1.1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 1.41M | 676k | 150k | 526k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (66%) | 614k | 367k | 386k | -19k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 38% of death and ice damage: fire or energy spells fit better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (300%) | 5.93M | 2.37M | 900k | 1.47M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (111%) | 3.73M | 1.85M | 344k | 1.50M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (102%) | 3.36M | 2.05M | 250k | 1.80M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (155%) | 2.42M | 1.22M | 645k | 579k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better; most profit one group at a time: 625k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (103%) | 2.00M | 835k | 125k | 710k | 1.8 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (161%) | 1.59M | 1.02M | 149k | 868k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (145%) | 1.49M | 669k | 197k | 472k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (122%) | 1.24M | 808k | 114k | 694k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (106%) | 1.23M | 568k | 148k | 420k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Best safe XP: Hero Fortress (3.00M). Best safe profit: Iksupan (2.02M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | 3.00M | 1.58M | 117k | 1.47M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (29%) | 2.78M | 2.17M | 151k | 2.02M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (37%) | 1.88M | 995k | 121k | 874k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (20%) | 1.53M | 746k | 97k | 649k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (31%) | 1.21M | 619k | 44k | 575k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19%; most profit with pulls of up to 6: 596k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (70%) | 4.51M | 2.24M | 323k | 1.91M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 3.30M | 1.58M | 385k | 1.20M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (51%) | 2.98M | 2.23M | 241k | 1.99M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (52%) | 2.43M | 818k | 184k | 634k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (56%) | 834k | 499k | 459k | 39k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 38% of death and ice damage: fire or energy spells fit better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (252%) | 7.57M | 3.03M | 1.05M | 1.97M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (92%) | 4.83M | 2.39M | 415k | 1.98M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (84%) | 4.38M | 2.66M | 302k | 2.36M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (96%) | 3.49M | 1.45M | 236k | 1.22M | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (130%) | 3.11M | 1.57M | 734k | 840k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better; most profit with pulls of up to 2: 863k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (136%) | 2.06M | 1.31M | 185k | 1.13M | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (121%) | 1.96M | 877k | 239k | 638k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (103%) | 1.62M | 1.05M | 138k | 915k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (88%) | 1.60M | 738k | 178k | 560k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Best safe XP: Hero Fortress (3.23M). Best safe profit: Iksupan (2.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (17%) | 3.23M | 1.70M | 124k | 1.58M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (25%) | 2.99M | 2.33M | 161k | 2.17M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 2.20M/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (32%) | 2.06M | 1.09M | 121k | 967k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (17%) | 1.57M | 767k | 140k | 627k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 666k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (78%) | 5.15M | 2.55M | 414k | 2.14M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | 4.78M | 2.37M | 325k | 2.05M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (71%) | 4.65M | 2.83M | 301k | 2.53M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (70%) | 3.88M | 2.09M | 333k | 1.76M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (55%) | 3.51M | 1.68M | 385k | 1.30M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (44%) | 3.27M | 2.44M | 245k | 2.20M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (45%) | 2.57M | 866k | 182k | 684k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (75%) | 1.69M | 780k | 175k | 604k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (43%) | 682k | 407k | 369k | 39k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (216%) | 8.11M | 3.24M | 1.06M | 2.18M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (86%) | 4.31M | 1.79M | 255k | 1.54M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (111%) | 3.33M | 1.69M | 720k | 967k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (118%) | 2.26M | 1.44M | 190k | 1.25M | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (103%) | 2.06M | 926k | 235k | 691k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (89%) | 1.74M | 1.13M | 137k | 996k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Best safe XP: Gazer Spectre (3.61M). Best safe profit: Iksupan (2.26M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 1.63M | 987k | 131k | 856k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (71%) | 5.46M | 2.60M | 349k | 2.25M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 5.35M | 2.65M | 402k | 2.24M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (69%) | 5.00M | 2.51M | 304k | 2.20M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (51%) | 4.95M | 2.46M | 314k | 2.15M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (62%) | 4.82M | 2.93M | 291k | 2.64M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (76%) | 4.41M | 1.84M | 246k | 1.59M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 4.10M | 2.21M | 326k | 1.89M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (78%) | 2.57M | 1.48M | 236k | 1.25M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (49%) | 2.13M | 1.45M | 234k | 1.22M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (70%) | 2.01M | 1.12M | 193k | 928k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (66%) | 1.70M | 1.11M | 198k | 912k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (60%) | 439k | 264k | 146k | 118k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (122%) | 3.93M | 2.33M | 396k | 1.93M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (110%) | 3.89M | 2.39M | 411k | 1.98M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (151%) | 3.37M | 2.04M | 392k | 1.65M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (145%) | 3.34M | 1.91M | 890k | 1.02M | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Gazer Spectre (3.81M). Best safe profit: Iksupan (2.40M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 1.71M | 1.04M | 127k | 908k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (72%) | 6.32M | 3.91M | 242k | 3.67M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (62%) | 5.66M | 2.70M | 340k | 2.36M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (59%) | 5.57M | 2.76M | 392k | 2.37M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (60%) | 5.18M | 2.60M | 297k | 2.30M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (45%) | 5.12M | 2.54M | 307k | 2.23M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (54%) | 4.98M | 3.03M | 283k | 2.75M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (68%) | 4.64M | 1.93M | 242k | 1.69M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (69%) | 2.67M | 1.54M | 228k | 1.31M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (44%) | 2.21M | 1.51M | 228k | 1.28M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (61%) | 2.09M | 1.16M | 187k | 976k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (58%) | 1.76M | 1.15M | 192k | 962k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (52%) | 439k | 265k | 141k | 124k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (108%) | 4.06M | 2.41M | 384k | 2.02M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (97%) | 4.03M | 2.48M | 398k | 2.08M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (135%) | 3.51M | 2.12M | 382k | 1.74M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (128%) | 3.48M | 1.99M | 842k | 1.15M | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Summer Court (4.47M). Best safe profit: Were Lions (2.49M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.47M | 2.22M | 277k | 1.94M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 3.12M | 1.88M | 257k | 1.63M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 2.29M | 1.56M | 223k | 1.34M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (67%) | 6.48M | 4.01M | 279k | 3.73M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (63%) | 5.94M | 2.98M | 309k | 2.67M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 5.88M | 2.80M | 332k | 2.47M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (52%) | 5.69M | 2.82M | 379k | 2.44M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (48%) | 5.18M | 3.15M | 275k | 2.88M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (61%) | 4.69M | 1.95M | 234k | 1.72M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (61%) | 2.75M | 1.58M | 221k | 1.36M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (54%) | 2.17M | 1.21M | 183k | 1.03M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (51%) | 1.83M | 1.20M | 188k | 1.01M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (46%) | 440k | 265k | 135k | 130k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (97%) | 4.19M | 2.48M | 372k | 2.11M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (87%) | 4.18M | 2.57M | 386k | 2.18M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (122%) | 3.63M | 2.19M | 371k | 1.82M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (115%) | 3.62M | 2.07M | 790k | 1.28M | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Summer Court (5.40M). Best safe profit: Were Lions (2.54M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 5.40M | 2.68M | 289k | 2.39M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (38%) | 5.23M | 1.76M | 332k | 1.43M | 2.0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 3.25M | 1.97M | 253k | 1.71M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 2.34M | 1.60M | 216k | 1.38M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (60%) | 6.78M | 4.20M | 267k | 3.93M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (57%) | 6.16M | 3.09M | 301k | 2.79M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 6.05M | 2.88M | 324k | 2.56M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (50%) | 6.01M | 3.66M | 283k | 3.37M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (47%) | 5.87M | 2.90M | 369k | 2.54M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (78%) | 4.30M | 2.65M | 375k | 2.27M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (55%) | 2.87M | 1.65M | 216k | 1.44M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 2.23M | 1.25M | 177k | 1.07M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (46%) | 1.89M | 1.24M | 182k | 1.06M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (41%) | 441k | 265k | 131k | 135k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (114%) | 4.50M | 2.57M | 1.00M | 1.57M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (87%) | 4.30M | 2.55M | 361k | 2.19M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (111%) | 3.76M | 2.27M | 363k | 1.91M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Summer Court (6.31M). Best safe profit: Prison -3 (3.07M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 6.31M | 3.13M | 347k | 2.79M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 5.97M | 2.96M | 362k | 2.59M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 5.48M | 3.33M | 262k | 3.07M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 5.35M | 1.80M | 326k | 1.48M | 2.0 | Sphinx 56%, Crypt Warden 44% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.48M | 2.37M | 359k | 2.01M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 3.36M | 2.03M | 250k | 1.78M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | 441k | 266k | 127k | 138k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (55%) | 7.04M | 4.35M | 259k | 4.10M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 6.92M | 3.30M | 328k | 2.97M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 6.28M | 3.15M | 295k | 2.86M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (71%) | 4.46M | 2.74M | 369k | 2.38M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (80%) | 4.40M | 2.61M | 353k | 2.26M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (54%) | 4.09M | 2.28M | 370k | 1.91M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (50%) | 2.95M | 1.70M | 211k | 1.48M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (41%) | 1.94M | 1.27M | 178k | 1.10M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (104%) | 4.66M | 2.66M | 963k | 1.70M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (102%) | 3.87M | 2.34M | 357k | 1.98M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Summer Court (6.35M). Best safe profit: Prison -3 (3.19M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (34%) | 6.35M | 3.15M | 338k | 2.82M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 6.14M | 3.04M | 354k | 2.69M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.75M | 2.88M | 270k | 2.61M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (35%) | 5.66M | 3.45M | 258k | 3.19M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (32%) | 5.35M | 1.80M | 318k | 1.49M | 2.0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 3.61M | 2.18M | 242k | 1.94M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.55M | 2.43M | 354k | 2.07M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 2.39M | 1.33M | 172k | 1.16M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 2.00M | 1.31M | 174k | 1.13M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 441k | 266k | 124k | 142k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 7.11M | 3.39M | 323k | 3.07M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 7.04M | 4.35M | 252k | 4.10M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (66%) | 4.58M | 2.82M | 362k | 2.45M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (73%) | 4.51M | 2.68M | 346k | 2.33M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (45%) | 3.02M | 1.74M | 207k | 1.53M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (96%) | 4.78M | 2.73M | 917k | 1.81M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (94%) | 3.98M | 2.40M | 351k | 2.05M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Summer Court (6.56M). Best safe profit: Prison -3 (3.72M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (32%) | 6.56M | 3.25M | 335k | 2.92M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 6.54M | 3.98M | 266k | 3.72M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 6.51M | 3.10M | 306k | 2.79M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (35%) | 6.40M | 3.17M | 348k | 2.82M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (36%) | 5.97M | 2.99M | 265k | 2.73M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 5.88M | 3.64M | 195k | 3.45M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (30%) | 5.66M | 1.91M | 314k | 1.59M | 2.0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 3.83M | 2.31M | 233k | 2.08M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 3.66M | 2.50M | 346k | 2.15M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 2.41M | 1.34M | 163k | 1.18M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 2.06M | 1.35M | 170k | 1.18M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (32%) | 442k | 266k | 120k | 146k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (60%) | 4.69M | 2.89M | 350k | 2.53M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (67%) | 4.60M | 2.73M | 335k | 2.39M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (42%) | 3.13M | 1.80M | 202k | 1.60M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (88%) | 4.97M | 2.84M | 873k | 1.96M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (88%) | 4.11M | 2.49M | 344k | 2.14M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (8.35M). Best safe profit: Were Hyenas (4.12M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 8.35M | 4.13M | 412k | 3.72M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 7.12M | 2.40M | 338k | 2.06M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | 6.97M | 4.32M | 194k | 4.12M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 6.93M | 4.22M | 262k | 3.96M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (30%) | 6.73M | 3.34M | 326k | 3.01M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 6.71M | 3.37M | 276k | 3.09M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 6.70M | 3.19M | 301k | 2.89M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 4.67M | 3.19M | 382k | 2.80M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 3.92M | 2.37M | 229k | 2.14M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 3.21M | 1.85M | 198k | 1.65M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (34%) | 2.50M | 1.40M | 163k | 1.23M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (32%) | 2.13M | 1.39M | 167k | 1.23M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (30%) | 442k | 267k | 117k | 149k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (56%) | 4.79M | 2.95M | 344k | 2.60M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | 4.72M | 2.80M | 330k | 2.47M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (82%) | 5.09M | 2.91M | 825k | 2.08M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (82%) | 4.22M | 2.55M | 338k | 2.21M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (8.50M). Best safe profit: Were Hyenas (4.14M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 8.50M | 4.21M | 404k | 3.81M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 7.81M | 3.92M | 277k | 3.65M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 7.66M | 3.65M | 305k | 3.34M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 7.32M | 4.46M | 318k | 4.14M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (36%) | 7.28M | 2.45M | 334k | 2.12M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (212%) | 9.54M | 6.06M | 2.44M | 3.62M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (248%) | 7.61M | 6.05M | 3.45M | 2.61M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (162%) | 7.32M | 4.48M | 1.46M | 3.02M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (223%) | 6.00M | 4.06M | 2.54M | 1.52M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (212%) | 5.38M | 2.96M | 3.26M | -293k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 140k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (167%) | 4.55M | 2.65M | 1.07M | 1.58M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (100%) | 4.43M | 714k | 680k | 34k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: 114k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (178%) | 4.00M | 2.03M | 2.45M | -425k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 68k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (192%) | 2.57M | 1.62M | 1.19M | 428k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (235%) | 1.97M | 1.05M | 1.68M | -631k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Nimmersatt's Dragons (8.61M). Best safe profit: Prison -3 (4.23M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 8.61M | 4.32M | 329k | 3.99M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 8.56M | 4.24M | 397k | 3.84M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 7.77M | 3.70M | 299k | 3.41M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 7.50M | 2.53M | 327k | 2.20M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (36%) | 7.47M | 4.55M | 313k | 4.23M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (200%) | 9.72M | 6.17M | 2.39M | 3.78M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (234%) | 7.80M | 6.21M | 3.40M | 2.80M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (153%) | 7.50M | 4.58M | 1.42M | 3.17M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (210%) | 6.15M | 4.16M | 2.50M | 1.66M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (200%) | 5.52M | 3.04M | 3.22M | -178k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 211k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (157%) | 4.65M | 2.71M | 1.04M | 1.68M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (94%) | 4.52M | 730k | 638k | 92k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: 128k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (168%) | 4.09M | 2.08M | 2.41M | -332k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 120k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (181%) | 2.64M | 1.67M | 1.17M | 499k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (221%) | 2.02M | 1.08M | 1.65M | -575k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (9.06M). Best safe profit: Were Hyenas (4.45M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (32%) | 9.06M | 4.49M | 405k | 4.08M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 8.99M | 4.51M | 334k | 4.18M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 8.78M | 4.18M | 306k | 3.88M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 8.58M | 2.89M | 402k | 2.49M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 7.81M | 4.75M | 318k | 4.43M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (188%) | 10.10M | 6.41M | 2.42M | 4.00M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (221%) | 8.05M | 6.40M | 3.40M | 3.00M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (144%) | 7.76M | 4.74M | 1.41M | 3.33M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (198%) | 6.33M | 4.28M | 2.49M | 1.79M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (188%) | 5.67M | 3.12M | 3.19M | -69k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 286k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (148%) | 4.80M | 2.80M | 1.03M | 1.77M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (89%) | 4.68M | 755k | 622k | 133k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (158%) | 4.21M | 2.14M | 2.39M | -252k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 172k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (170%) | 2.70M | 1.70M | 1.13M | 571k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (209%) | 2.07M | 1.10M | 1.62M | -519k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Cobra Bastion (9.33M). Best safe profit: Were Hyenas (4.67M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 9.33M | 4.45M | 361k | 4.08M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 9.26M | 4.59M | 399k | 4.19M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 9.07M | 4.55M | 327k | 4.23M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (37%) | 8.58M | 2.89M | 394k | 2.50M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (77%) | 10.71M | 4.28M | 495k | 3.78M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (178%) | 10.32M | 6.55M | 2.38M | 4.17M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (209%) | 8.22M | 6.54M | 3.35M | 3.19M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (136%) | 7.93M | 4.85M | 1.37M | 3.47M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (150%) | 7.25M | 4.23M | 1.74M | 2.49M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (188%) | 6.49M | 4.39M | 2.46M | 1.93M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (178%) | 5.84M | 3.22M | 3.18M | 37k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 356k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (84%) | 4.78M | 770k | 579k | 191k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (150%) | 4.31M | 2.19M | 2.35M | -163k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 226k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (161%) | 2.77M | 1.75M | 1.11M | 643k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (198%) | 2.13M | 1.13M | 1.60M | -466k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Cobra Bastion (9.47M). Best safe profit: Were Hyenas (4.85M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (36%) | 9.47M | 4.51M | 356k | 4.16M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 9.34M | 4.69M | 324k | 4.36M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 9.33M | 4.62M | 392k | 4.23M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 8.85M | 2.98M | 390k | 2.59M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 10.75M | 4.29M | 439k | 3.85M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (79%) | 4.88M | 788k | 543k | 245k | 1.9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (169%) | 10.53M | 6.69M | 2.35M | 4.34M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (198%) | 8.40M | 6.68M | 3.30M | 3.38M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (129%) | 8.12M | 4.96M | 1.34M | 3.62M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (143%) | 7.43M | 4.33M | 1.71M | 2.62M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (178%) | 6.64M | 4.49M | 2.42M | 2.07M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (169%) | 5.96M | 3.28M | 3.13M | 155k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 434k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (142%) | 4.41M | 2.24M | 2.30M | -70k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 276k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (153%) | 2.84M | 1.79M | 1.08M | 716k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (188%) | 2.17M | 1.16M | 1.56M | -407k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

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
