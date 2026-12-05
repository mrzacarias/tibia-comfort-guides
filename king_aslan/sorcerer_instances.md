# King Aslan instanced hunts: sorcerer (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo sorcerer makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a sorcerer and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical sorcerer handles safely: 50: 204k (Cyclop Edron); 100: 295k (Cyclop Edron); 150: 724k (Stonerefiner); 200: 859k (Ancient Scarab); 250: 861k (Ancient Scarab); 300: 1.87M (Hero Fortress); 400: 2.33M (Hero Fortress); 500: 2.44M (Hero Fortress); 600: 3.03M (Asura Mirror); 800: 4.01M (Asura Mirror); 1000: 4.74M (Asura Mirror).
- **Danger:** a sorcerer has about a third of a knight's health, so many instances are **Hard** (the worst round takes 40% to 80% of your health) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested sorcerer hunted the Hero instance at levels 214 to 225, where it shows as Hard (about 55%). 15.25's Mana Buffer (a hit that would kill you drains mana instead, 10 mana per point of damage) is a last save; the numbers don't count it.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Death Echo (`exevo mort ora`, from level 120) > Avalanche rune. Below 120, Avalanche alone.
  - Eight or more: Hell's Core (`exevo gran mas flam`) first. The numbers give it to the 8-monster pulls only.
  - One monster: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. A Hell's Core cast right after Death Echo does death damage.
  - Healing: `exura` at 90% health, `exura gran` at 70%, `exura vita` at 40%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. Avalanche runes count as supplies (64 gold each).
- **Staff and wand shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a sorcerer's supplies stay far below a knight's in the same instance.
- **Magic Shield (`utamo vita`) is not in the macro or the numbers.**
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.8 times slower than a tested sorcerer (two Hero hunts, levels 214 to 225, magic level 83; the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 2.8 times the model's, as far as the respawn allows. The model's fights also last about twice as long per kill as the real ones, so it spent far more supplies per kill than the hunts (95 gold against 48): supplies are cut in half.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical sorcerer: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 (energy, 18 mana a shot) and no imbuements (as the tested hunt): a Void imbuement's mana leech lowers the supplies. Spell damage uses Canary's formulas (King Aslan runs on Canary); Death Echo, too new for Canary, uses its TibiaWiki base power the same way. No Wheel spell augments. Area spells hit the whole pull.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull, with each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), as a share of your health (half boxes against a wall, as the tested hunt: melee in full from at most 5 monsters). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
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
- **Hero Fortress** (the Hero instance), level 214 to about 218, magic level 83, 9.6 minutes, December 2026: 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1,643 an hour, **1.83M raw XP an hour** (the kills times TibiaWiki's experience, within 54 points), 82k supplies and 260k healing an hour; the loot was worth 98k at NPC prices (about 610k an hour; the Hunt Analyser said 819k with its own prices). That's 1.6 times the Global drop rates' value: rare crown items swing a 10-minute sample, so the guide keeps King Aslan's 2×. The model before calibration, at 216 (mid-hunt) with magic level 83: 613 kills, 668k raw XP an hour, 95 gold of supplies a kill (the hunt: 50), damage taken 566k an hour after the pace factor (the hunt's healing: 260k). Played in half boxes against a wall, no imbuements, no Magic Shield.
- **Hero Fortress again**, the same sorcerer right after, level ~218 to ~225, 11.8 minutes: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,762 an hour, **1.96M raw XP an hour** (exactly the kills times TibiaWiki's experience), 81k supplies and 298k healing an hour; the loot was worth 161k at NPC prices (about 820k an hour), 2.0 times the Global drop rates' value. The model before calibration, at 221: 615 kills, 94 gold of supplies a kill (the hunt: 46). The two hunts set the 2.8 pace factor and the supplies cut.
- For comparison, a level 235 knight in the same instance made 1,526 kills and 1.70M raw XP an hour, with 234k supplies (the knight guide).

## Levels 50–100

Best safe XP: Cyclop Edron (204k). Best safe profit: Cyclop Edron (44k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (40%) | 204k | 62k | 18k | 44k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (787%) | 1.43M | 882k | 559k | 322k | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (163%) | 720k | 379k | 159k | 220k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (82%) | 539k | 0 | 64k | -64k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (105%) | 511k | 262k | 60k | 202k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Deadly (97%) | 482k | 346k | 42k | 304k | 3.5 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (332%) | 386k | 204k | 233k | -29k | 1.1 | Gazer Spectre 100% |

## Levels 100–150

Best safe XP: Cyclop Edron (295k). Best safe profit: Cyclop Edron (85k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (40%) | 295k | 90k | 5k | 85k | 3.1 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (66%) | 620k | 318k | 24k | 293k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (51%) | 598k | 429k | 17k | 413k | 3.3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (48%) | 255k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (460%) | 2.11M | 1.31M | 284k | 1.02M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (102%) | 1.13M | 595k | 102k | 492k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (195%) | 906k | 479k | 145k | 333k | 1.1 | Gazer Spectre 100% |

## Levels 150–200

Best safe XP: Stonerefiner (724k). Best safe profit: Stonerefiner (500k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (36%) | 724k | 520k | 20k | 500k | 3.3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (34%) | 391k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (31%) | 360k | 110k | 13k | 96k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (72%) | 1.55M | 816k | 86k | 731k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (47%) | 715k | 366k | 27k | 340k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (280%) | 2.13M | 1.15M | 299k | 850k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (191%) | 1.74M | 1.30M | 211k | 1.09M | 3.1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (356%) | 1.51M | 455k | 499k | -44k | 2.7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Deadly (81%) | 822k | 355k | 80k | 275k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 301k/h |

## Levels 200–250

Best safe XP: Ancient Scarab (859k). Best safe profit: Stonerefiner (562k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (39%) | 859k | 440k | 36k | 404k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (28%) | 826k | 594k | 31k | 562k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (26%) | 508k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (23%) | 418k | 128k | 11k | 117k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (55%) | 1.74M | 919k | 79k | 839k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (61%) | 1.12M | 545k | 121k | 424k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 450k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (211%) | 2.43M | 1.31M | 268k | 1.04M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (147%) | 1.98M | 1.48M | 193k | 1.29M | 3.1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (275%) | 1.77M | 533k | 388k | 145k | 2.7 | Burster Spectre 100% |

## Levels 250–300

Best safe XP: Ancient Scarab (861k). Best safe profit: Stonerefiner (590k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (32%) | 861k | 441k | 34k | 407k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (23%) | 850k | 611k | 21k | 590k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (21%) | 552k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (51%) | 2.10M | 1.11M | 90k | 1.02M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (77%) | 1.73M | 730k | 118k | 613k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (55%) | 1.70M | 1.32M | 88k | 1.23M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (49%) | 1.18M | 578k | 82k | 496k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (372%) | 5.29M | 2.11M | 819k | 1.30M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (190%) | 3.33M | 1.65M | 329k | 1.32M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (183%) | 3.00M | 1.83M | 238k | 1.59M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (141%) | 2.67M | 1.33M | 231k | 1.10M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (228%) | 2.16M | 1.09M | 598k | 494k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better; most profit one group at a time: 549k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (108%) | 2.06M | 1.34M | 216k | 1.12M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (123%) | 1.65M | 556k | 138k | 418k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (129%) | 1.42M | 908k | 136k | 772k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (223%) | 1.33M | 597k | 184k | 413k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (133%) | 1.26M | 603k | 137k | 466k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (179%) | 1.10M | 506k | 136k | 370k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (124%) | 464k | 278k | 354k | -76k | 2.2 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 38% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -28k/h |

## Levels 300–350

Best safe XP: Hero Fortress (1.87M). Best safe profit: Hero Fortress (913k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (38%) | 1.87M | 985k | 72k | 913k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | 1.21M | 945k | 36k | 909k | 1.4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (40%) | 958k | 413k | 64k | 349k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 388k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (27%) | 865k | 443k | 33k | 410k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (18%) | 856k | 615k | 9k | 606k | 3.3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (65%) | 1.82M | 769k | 115k | 654k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (73%) | 1.35M | 713k | 88k | 624k | 1.1 | Gazer Spectre 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (314%) | 5.43M | 2.17M | 768k | 1.40M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (160%) | 3.46M | 1.71M | 318k | 1.40M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (155%) | 3.14M | 1.91M | 230k | 1.68M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (119%) | 2.73M | 1.36M | 221k | 1.13M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (192%) | 2.23M | 1.13M | 547k | 580k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (91%) | 2.12M | 1.38M | 209k | 1.17M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (103%) | 1.74M | 586k | 135k | 451k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (109%) | 1.47M | 941k | 135k | 806k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (188%) | 1.40M | 628k | 179k | 449k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (112%) | 1.30M | 622k | 130k | 492k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (151%) | 1.15M | 529k | 131k | 398k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (105%) | 504k | 301k | 338k | -37k | 2.2 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 38% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -2k/h |

## Levels 350–400

Best safe XP: Hero Fortress (2.29M). Best safe profit: Iksupan (1.32M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (37%) | 2.29M | 1.21M | 93k | 1.12M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (40%) | 1.82M | 1.41M | 91k | 1.32M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (36%) | 1.29M | 627k | 118k | 509k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 538k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (23%) | 955k | 489k | 20k | 469k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (16%) | 939k | 674k | 14k | 661k | 3.3 | Stonerefiner 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (79%) | 2.28M | 1.49M | 209k | 1.28M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (56%) | 1.90M | 802k | 115k | 688k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (64%) | 1.46M | 773k | 88k | 685k | 1.1 | Gazer Spectre 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (272%) | 5.77M | 2.30M | 767k | 1.54M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (139%) | 3.66M | 1.81M | 314k | 1.50M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (134%) | 3.30M | 2.01M | 227k | 1.78M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (103%) | 2.91M | 1.44M | 222k | 1.22M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (166%) | 2.37M | 1.20M | 533k | 666k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (89%) | 1.83M | 615k | 132k | 483k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (141%) | 1.74M | 800k | 184k | 616k | 2.4 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (94%) | 1.61M | 1.02M | 138k | 887k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (163%) | 1.47M | 658k | 174k | 484k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (97%) | 1.37M | 657k | 128k | 529k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (86%) | 484k | 290k | 267k | 22k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 400–450

Best safe XP: Hero Fortress (2.33M). Best safe profit: Iksupan (1.37M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (33%) | 2.33M | 1.23M | 89k | 1.14M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (59%) | 2.64M | 1.12M | 168k | 949k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (69%) | 2.38M | 1.55M | 203k | 1.34M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (77%) | 2.37M | 1.77M | 173k | 1.60M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (79%) | 1.90M | 642k | 128k | 513k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (79%) | 1.16M | 701k | 95k | 607k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (122%) | 3.88M | 1.85M | 255k | 1.60M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (119%) | 3.55M | 1.78M | 224k | 1.56M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (173%) | 2.79M | 1.66M | 293k | 1.36M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (160%) | 2.77M | 1.70M | 302k | 1.40M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (115%) | 2.40M | 1.45M | 289k | 1.16M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (199%) | 2.37M | 1.35M | 681k | 673k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (128%) | 1.83M | 1.05M | 172k | 881k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (98%) | 1.51M | 1.03M | 169k | 861k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (120%) | 1.43M | 796k | 140k | 656k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (116%) | 1.20M | 789k | 145k | 644k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (110%) | 312k | 188k | 106k | 82k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Hero Fortress (2.40M). Best safe profit: Iksupan (1.71M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (29%) | 2.40M | 1.27M | 87k | 1.18M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | 2.33M | 1.81M | 107k | 1.71M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (53%) | 2.76M | 1.17M | 166k | 1.00M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (62%) | 2.46M | 1.60M | 198k | 1.40M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (69%) | 2.42M | 1.81M | 168k | 1.64M | 3.1 | Werelion 51%, Werelioness 49% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (71%) | 1.22M | 736k | 92k | 643k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (109%) | 4.02M | 1.92M | 248k | 1.67M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (106%) | 3.68M | 1.85M | 219k | 1.63M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (154%) | 2.89M | 1.71M | 285k | 1.43M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (143%) | 2.86M | 1.76M | 293k | 1.47M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (103%) | 2.50M | 1.51M | 282k | 1.23M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (178%) | 2.48M | 1.41M | 646k | 768k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (115%) | 1.90M | 1.09M | 166k | 925k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (88%) | 1.57M | 1.07M | 165k | 904k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (108%) | 1.48M | 827k | 136k | 691k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (104%) | 1.25M | 821k | 141k | 680k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (99%) | 312k | 188k | 102k | 86k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Hero Fortress (2.44M). Best safe profit: Iksupan (1.76M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (27%) | 2.44M | 1.29M | 83k | 1.21M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (35%) | 2.39M | 1.86M | 103k | 1.76M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (79%) | 2.77M | 1.33M | 260k | 1.07M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (56%) | 2.55M | 1.66M | 192k | 1.47M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (62%) | 2.49M | 1.87M | 161k | 1.71M | 3.1 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (79%) | 1.63M | 1.11M | 162k | 948k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (64%) | 1.27M | 765k | 89k | 676k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (98%) | 4.18M | 1.99M | 243k | 1.75M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (96%) | 3.79M | 1.90M | 213k | 1.69M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (139%) | 2.97M | 1.76M | 276k | 1.49M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (130%) | 2.97M | 1.83M | 284k | 1.54M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (93%) | 2.58M | 1.56M | 274k | 1.28M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (161%) | 2.57M | 1.47M | 608k | 863k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (104%) | 1.96M | 1.13M | 161k | 965k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (97%) | 1.54M | 860k | 133k | 727k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (94%) | 1.30M | 853k | 137k | 715k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (89%) | 313k | 188k | 98k | 90k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Hero Fortress (2.49M). Best safe profit: Iksupan (1.76M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (24%) | 2.49M | 1.31M | 77k | 1.24M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (75%) | 3.84M | 1.90M | 212k | 1.69M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (72%) | 2.86M | 1.37M | 253k | 1.12M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (51%) | 2.63M | 1.71M | 188k | 1.52M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (57%) | 2.53M | 1.90M | 157k | 1.74M | 3.1 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (72%) | 1.67M | 1.14M | 156k | 980k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (58%) | 1.33M | 804k | 87k | 716k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (90%) | 4.30M | 2.05M | 237k | 1.81M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (88%) | 3.94M | 1.98M | 208k | 1.77M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (118%) | 3.06M | 1.88M | 276k | 1.61M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (127%) | 3.05M | 1.81M | 267k | 1.54M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (147%) | 2.68M | 1.53M | 570k | 958k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (85%) | 2.67M | 1.62M | 267k | 1.35M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (95%) | 2.04M | 1.17M | 158k | 1.02M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (89%) | 1.59M | 885k | 128k | 757k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (86%) | 1.34M | 880k | 133k | 747k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (81%) | 313k | 189k | 95k | 94k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Asura Mirror (3.03M). Best safe profit: Iksupan (1.79M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.03M | 1.28M | 155k | 1.13M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (69%) | 3.95M | 1.96M | 207k | 1.75M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (75%) | 3.21M | 1.73M | 211k | 1.52M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 2.92M | 1.40M | 249k | 1.15M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (78%) | 2.75M | 1.66M | 263k | 1.40M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (47%) | 2.71M | 1.76M | 183k | 1.58M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (66%) | 1.71M | 1.16M | 153k | 1.01M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (79%) | 1.38M | 905k | 130k | 775k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (54%) | 1.37M | 829k | 85k | 744k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (75%) | 313k | 189k | 92k | 96k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (82%) | 4.38M | 2.09M | 231k | 1.86M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (81%) | 4.01M | 2.01M | 204k | 1.81M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (145%) | 3.31M | 1.89M | 762k | 1.13M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (109%) | 3.17M | 1.95M | 272k | 1.68M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (117%) | 3.13M | 1.86M | 261k | 1.59M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (92%) | 2.91M | 1.62M | 268k | 1.35M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (87%) | 2.09M | 1.21M | 154k | 1.05M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Asura Mirror (3.43M). Best safe profit: Iksupan (1.79M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 3.43M | 1.45M | 153k | 1.29M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (76%) | 4.53M | 2.16M | 228k | 1.93M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (77%) | 4.36M | 2.16M | 268k | 1.89M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (75%) | 4.08M | 2.05M | 199k | 1.85M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (64%) | 4.02M | 1.99M | 201k | 1.79M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (70%) | 3.38M | 1.83M | 209k | 1.62M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (61%) | 3.02M | 1.45M | 245k | 1.20M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (72%) | 2.83M | 1.71M | 258k | 1.45M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (71%) | 2.53M | 1.72M | 257k | 1.47M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (60%) | 2.45M | 1.48M | 178k | 1.30M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (73%) | 1.42M | 930k | 127k | 802k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (69%) | 314k | 189k | 90k | 99k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (134%) | 3.40M | 1.94M | 729k | 1.21M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (101%) | 3.25M | 2.00M | 267k | 1.73M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (108%) | 3.21M | 1.90M | 256k | 1.65M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (85%) | 2.99M | 1.67M | 265k | 1.40M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (81%) | 2.15M | 1.24M | 151k | 1.08M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Asura Mirror (3.48M). Best safe profit: Iksupan (1.83M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 3.48M | 1.47M | 148k | 1.32M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (80%) | 4.70M | 2.36M | 209k | 2.15M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (75%) | 4.65M | 2.83M | 202k | 2.63M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (71%) | 4.62M | 2.20M | 223k | 1.98M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (71%) | 4.55M | 2.25M | 264k | 1.99M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | 4.14M | 2.06M | 198k | 1.86M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (65%) | 3.40M | 1.84M | 202k | 1.64M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (79%) | 3.06M | 1.71M | 258k | 1.45M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (67%) | 2.92M | 1.77M | 253k | 1.51M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (66%) | 2.60M | 1.77M | 251k | 1.52M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (56%) | 2.55M | 1.54M | 176k | 1.37M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (75%) | 2.22M | 1.28M | 148k | 1.13M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (68%) | 1.47M | 960k | 124k | 836k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (64%) | 314k | 189k | 87k | 102k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (125%) | 3.53M | 2.02M | 696k | 1.32M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (94%) | 3.33M | 2.05M | 258k | 1.79M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (101%) | 3.27M | 1.94M | 248k | 1.69M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Asura Mirror (3.53M). Best safe profit: Iksupan (1.84M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (34%) | 3.53M | 1.49M | 147k | 1.35M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (77%) | 5.03M | 3.11M | 179k | 2.93M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (73%) | 4.93M | 3.00M | 200k | 2.80M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (75%) | 4.77M | 2.39M | 204k | 2.19M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (66%) | 4.76M | 2.27M | 219k | 2.05M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 4.60M | 2.28M | 257k | 2.02M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (55%) | 4.19M | 2.08M | 192k | 1.89M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (74%) | 3.15M | 1.76M | 254k | 1.50M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (63%) | 3.00M | 1.81M | 248k | 1.56M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (62%) | 2.67M | 1.82M | 248k | 1.58M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (52%) | 2.61M | 1.58M | 173k | 1.40M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (70%) | 2.28M | 1.32M | 145k | 1.17M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (63%) | 1.51M | 990k | 122k | 867k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (60%) | 314k | 189k | 85k | 104k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (117%) | 3.61M | 2.07M | 661k | 1.40M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (88%) | 3.41M | 2.10M | 253k | 1.84M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (94%) | 3.36M | 1.99M | 244k | 1.75M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Asura Mirror (4.01M). Best safe profit: Were Lions (1.94M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (72%) | 5.44M | 2.59M | 224k | 2.37M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (69%) | 5.03M | 3.06M | 196k | 2.87M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (72%) | 5.03M | 3.11M | 175k | 2.94M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (70%) | 4.87M | 2.45M | 199k | 2.25M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (63%) | 4.66M | 2.31M | 251k | 2.06M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (244%) | 6.14M | 3.90M | 1.79M | 2.11M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (279%) | 5.41M | 4.30M | 2.55M | 1.76M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (199%) | 5.20M | 3.18M | 1.14M | 2.04M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (259%) | 4.27M | 2.88M | 1.89M | 998k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (242%) | 3.83M | 2.11M | 2.39M | -283k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 66k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (206%) | 3.23M | 1.88M | 824k | 1.06M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (208%) | 2.84M | 1.44M | 1.78M | -338k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 37k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (222%) | 1.83M | 1.15M | 865k | 287k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (120%) | 1.75M | 282k | 205k | 77k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (265%) | 1.40M | 747k | 1.23M | -478k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Asura Mirror (4.10M). Best safe profit: Were Lions (2.04M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 6.08M | 3.01M | 302k | 2.71M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (68%) | 5.52M | 2.63M | 220k | 2.41M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (68%) | 5.42M | 2.72M | 207k | 2.52M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (65%) | 5.18M | 3.15M | 193k | 2.96M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (68%) | 5.04M | 3.12M | 171k | 2.95M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (230%) | 6.28M | 3.99M | 1.76M | 2.23M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (263%) | 5.54M | 4.41M | 2.52M | 1.89M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (187%) | 5.33M | 3.26M | 1.11M | 2.15M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (244%) | 4.37M | 2.96M | 1.86M | 1.10M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (228%) | 3.93M | 2.16M | 2.36M | -201k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 117k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (194%) | 3.31M | 1.93M | 800k | 1.13M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (123%) | 3.22M | 519k | 462k | 56k | 1.9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: 87k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (196%) | 2.91M | 1.48M | 1.75M | -271k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 74k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (210%) | 1.88M | 1.18M | 846k | 338k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (250%) | 1.44M | 766k | 1.20M | -438k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Asura Mirror (4.53M). Best safe profit: Were Lions (2.23M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (63%) | 6.44M | 3.19M | 308k | 2.88M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (64%) | 5.82M | 2.77M | 223k | 2.55M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (64%) | 5.64M | 2.83M | 209k | 2.62M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (61%) | 5.41M | 3.29M | 195k | 3.10M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (65%) | 5.38M | 3.33M | 179k | 3.15M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (218%) | 6.51M | 4.14M | 1.77M | 2.37M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (248%) | 5.72M | 4.55M | 2.51M | 2.04M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (177%) | 5.51M | 3.37M | 1.11M | 2.26M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (231%) | 4.50M | 3.04M | 1.85M | 1.19M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (216%) | 4.03M | 2.22M | 2.34M | -123k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 171k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (183%) | 3.41M | 1.99M | 793k | 1.20M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (116%) | 3.33M | 537k | 451k | 85k | 1.9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (186%) | 2.99M | 1.52M | 1.73M | -213k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 112k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (198%) | 1.92M | 1.21M | 820k | 390k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (237%) | 1.47M | 784k | 1.18M | -398k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Asura Mirror (4.65M). Best safe profit: Were Lions (2.26M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (60%) | 6.58M | 3.26M | 303k | 2.96M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (62%) | 6.05M | 3.04M | 203k | 2.83M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (61%) | 5.89M | 2.80M | 219k | 2.59M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (61%) | 5.62M | 3.48M | 174k | 3.31M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (58%) | 5.55M | 3.38M | 192k | 3.19M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (207%) | 6.65M | 4.22M | 1.73M | 2.49M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (236%) | 5.84M | 4.65M | 2.48M | 2.17M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (168%) | 5.64M | 3.45M | 1.08M | 2.37M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (219%) | 4.61M | 3.12M | 1.83M | 1.29M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (205%) | 4.15M | 2.29M | 2.33M | -47k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 220k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (174%) | 3.49M | 2.04M | 771k | 1.26M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (110%) | 3.39M | 548k | 420k | 128k | 1.9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (176%) | 3.06M | 1.55M | 1.70M | -150k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 150k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (188%) | 1.97M | 1.24M | 803k | 441k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (224%) | 1.51M | 805k | 1.16M | -360k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Asura Mirror (4.74M). Best safe profit: Were Lions (2.26M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (57%) | 6.63M | 3.28M | 298k | 2.99M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (59%) | 6.17M | 3.10M | 200k | 2.90M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (58%) | 6.03M | 2.87M | 215k | 2.66M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (58%) | 5.83M | 3.61M | 168k | 3.44M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (58%) | 5.73M | 3.49M | 232k | 3.26M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (197%) | 6.77M | 4.30M | 1.70M | 2.60M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (224%) | 5.97M | 4.75M | 2.44M | 2.31M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (160%) | 5.77M | 3.53M | 1.05M | 2.47M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (176%) | 5.28M | 3.08M | 1.34M | 1.74M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (208%) | 4.72M | 3.19M | 1.80M | 1.39M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (195%) | 4.24M | 2.33M | 2.30M | 37k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 276k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (105%) | 3.47M | 560k | 394k | 166k | 1.9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (168%) | 3.13M | 1.59M | 1.67M | -83k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 186k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (179%) | 2.02M | 1.27M | 781k | 493k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (214%) | 1.54M | 823k | 1.14M | -317k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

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
