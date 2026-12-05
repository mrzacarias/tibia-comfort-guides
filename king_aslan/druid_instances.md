# King Aslan instanced hunts: druid (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo druid makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a druid and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical druid handles safely: 50: 210k (Cyclop Edron); 100: 299k (Cyclop Edron); 150: 765k (Stonerefiner); 200: 838k (Stonerefiner); 250: 838k (Stonerefiner); 300: 1.88M (Hero Fortress); 400: 2.31M (Hero Fortress); 500: 2.59M (Asura Mirror); 600: 3.47M (Asura Mirror); 800: 4.54M (Asura Mirror); 1000: 5.21M (Asura Mirror).
- **Danger:** a druid has about a third of a knight's health, so many instances are **Hard** (the worst round takes 40% to 80% of your health) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested druid hunted the Hero instance at about levels 215 to 227, where it shows as Hard (about 55% at 200).
- **Element presets:** the numbers use an **ice** macro. Where an instance's monsters take clearly more earth, the Notes say so: switch to an earth preset there (Forked Thorns `exevo fur tera`, Strong Terra Strike `exori gran tera`, stone shower rune). In the tested Hero hunts (Heroes take 90% ice, 50% earth) trading Forked Thorns for Strong Ice Wave gave 17% more kills and 28% fewer supplies per kill.
- **The macro the numbers use** (King Aslan's macro helper, 5 attack slots):
  1. Eternal Winter (`exevo gran mas frigo`) on 6+ (from level 60), first.
  2. Forked Glacier (`exevo fur frigo`) on 1+ (from 90), first.
  3. Strong Ice Wave (`exevo gran frigo hur`) on 1+ (from 40), first; the tested druid had its Wheel of Destiny upgrade.
  4. Avalanche rune on 2+, second (64 gold each, counted in the supplies).
  5. Strong Ice Strike (`exori gran frigo`) on 1+ (from 80), fifth. Below 90, Ice Strike (`exori frigo`) on 1+ fills the free slot.
  - Stance: Elemental Synthesis (`utito dru`): 10% of your magic level added to ice and earth.
  - Healing: `exura` at 90% health, `exura gran` at 80%, `exura vita` at 60%; great mana potion at 70% mana, strong health potion at 50% health. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Staff shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a druid's supplies stay well below a knight's in the same instance.
- **No imbuements in the numbers** (as the tested hunts), no Magic Shield.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.6 times slower than the tested druid (level ~220 to 227, magic level 83; the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 2.6 times the model's, as far as the respawn allows; supplies per kill are cut to 72%. The other tested hunt checks it (the model: 1,567 kills an hour, the hunt: 1,512).
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical druid: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 and no imbuements (as the tested hunts). Spell damage uses Canary's formulas (King Aslan runs on Canary); Forked Glacier, too new for Canary, uses its TibiaWiki base power the same way; Strong Ice Wave's strength with the Wheel upgrade is fitted on the two tested hunts. Area spells hit the whole pull; Forked Glacier chains to 7 monsters.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull, with each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), as a share of your health (half boxes against a wall: melee in full from at most 5 monsters). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical druid has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level ~215 to 220, magic level 83, 12.8 minutes, December 2026, with Forked Thorns (earth) in the macro: 323 kills (Hero 136, Vicious Squire 112, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,512 an hour, **1.69M raw XP an hour** (exactly the kills times TibiaWiki's experience), 206k supplies (137 a kill) and 401k healing an hour; the loot was worth about 580k an hour at NPC prices (no grapes or great health potions picked up). Half boxes, no imbuements, Elemental Synthesis.
- **Hero Fortress again**, the same druid right after, level ~220 to 227, 10.8 minutes, with Strong Ice Wave (and its Wheel upgrade) in Forked Thorns' place: 320 kills (Hero 134, Vicious Squire 109, Renegade Knight 47, Vile Grandmaster 27, Lich 3) = 1,770 an hour, **1.98M raw XP an hour**, 174k supplies (98 a kill) and 432k healing an hour; loot about 614k an hour at NPC prices. The model before calibration, at 222: 691 kills an hour and 136 gold of supplies a kill. This hunt sets the pace and the supplies; the first one checks them.
- For comparison, in the same instance: a level 214 to 225 sorcerer about 1.9M raw XP an hour with 82k supplies, a level 235 knight 1.70M (1.96M with Blood Rage) (the other guides).

## Levels 50–100

Best safe XP: Cyclop Edron (210k). Best safe profit: Cyclop Edron (1k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (40%) | 210k | 64k | 62k | 1k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (787%) | 1.86M | 1.15M | 661k | 491k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (163%) | 958k | 505k | 226k | 279k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (332%) | 702k | 371k | 440k | -69k | 1.1 | Gazer Spectre 100% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Deadly (97%) | 540k | 388k | 64k | 324k | 3.5 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (100%) | 517k | 265k | 91k | 174k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (82%) | 215k | 0 | 45k | -45k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |

## Levels 100–150

Best safe XP: Cyclop Edron (299k). Best safe profit: Cyclop Edron (66k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (40%) | 299k | 91k | 25k | 66k | 3.1 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (66%) | 642k | 329k | 53k | 277k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (51%) | 615k | 442k | 77k | 365k | 3.3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (48%) | 233k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (460%) | 2.64M | 1.64M | 390k | 1.25M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (102%) | 1.40M | 735k | 176k | 560k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (195%) | 1.36M | 718k | 398k | 319k | 1.1 | Gazer Spectre 100% |

## Levels 150–200

Best safe XP: Stonerefiner (765k). Best safe profit: Stonerefiner (502k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (36%) | 765k | 550k | 54k | 495k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (31%) | 343k | 105k | 34k | 70k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (34%) | 266k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (72%) | 1.61M | 851k | 153k | 697k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (47%) | 709k | 363k | 55k | 308k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (280%) | 2.61M | 1.41M | 443k | 968k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (191%) | 2.29M | 1.71M | 277k | 1.43M | 3.1 | Werelion 51%, Werelioness 49% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Deadly (82%) | 1.16M | 567k | 166k | 401k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (356%) | 808k | 244k | 899k | -655k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 200–250

Best safe XP: Stonerefiner (838k). Best safe profit: Stonerefiner (546k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (26%) | 838k | 602k | 63k | 539k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (39%) | 824k | 422k | 64k | 358k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (23%) | 404k | 123k | 26k | 97k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (26%) | 299k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (55%) | 1.82M | 962k | 146k | 816k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (57%) | 1.25M | 608k | 136k | 472k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (211%) | 3.00M | 1.62M | 407k | 1.21M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (147%) | 2.62M | 1.96M | 258k | 1.70M | 3.1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (275%) | 948k | 286k | 735k | -449k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 250–300

Best safe XP: Stonerefiner (838k). Best safe profit: Stonerefiner (547k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (21%) | 838k | 602k | 62k | 540k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (32%) | 832k | 426k | 60k | 366k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (19%) | 408k | 124k | 21k | 103k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (77%) | 2.25M | 951k | 255k | 696k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (51%) | 2.08M | 1.09M | 152k | 943k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (55%) | 1.80M | 1.40M | 168k | 1.24M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (46%) | 1.27M | 620k | 129k | 491k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (372%) | 5.20M | 2.08M | 1.17M | 905k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (183%) | 3.75M | 2.28M | 403k | 1.88M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (228%) | 3.68M | 1.86M | 543k | 1.32M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (190%) | 3.34M | 1.65M | 537k | 1.12M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (141%) | 3.15M | 1.56M | 376k | 1.19M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (108%) | 2.45M | 1.59M | 354k | 1.24M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (123%) | 2.17M | 731k | 375k | 355k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (223%) | 1.99M | 893k | 382k | 511k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (133%) | 1.69M | 811k | 385k | 427k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (129%) | 1.58M | 1.01M | 314k | 694k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (179%) | 1.40M | 646k | 321k | 325k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (128%) | 1.07M | 637k | 455k | 182k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |

## Levels 300–350

Best safe XP: Hero Fortress (1.88M). Best safe profit: Iksupan (969k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (38%) | 1.88M | 992k | 135k | 857k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | 1.46M | 1.13M | 166k | 969k | 1.4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (39%) | 1.32M | 644k | 127k | 517k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (27%) | 843k | 432k | 58k | 374k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (18%) | 838k | 602k | 62k | 540k | 3.3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (65%) | 2.31M | 975k | 250k | 724k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (73%) | 1.98M | 1.05M | 327k | 720k | 1.1 | Gazer Spectre 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (314%) | 5.30M | 2.12M | 1.11M | 1.01M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (155%) | 3.83M | 2.33M | 390k | 1.94M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (192%) | 3.69M | 1.86M | 503k | 1.36M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (160%) | 3.45M | 1.71M | 522k | 1.19M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (119%) | 3.18M | 1.58M | 364k | 1.21M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (91%) | 2.56M | 1.66M | 344k | 1.32M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (103%) | 2.21M | 746k | 368k | 378k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (188%) | 2.06M | 922k | 374k | 548k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (112%) | 1.74M | 833k | 377k | 455k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (109%) | 1.61M | 1.03M | 305k | 721k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (151%) | 1.46M | 673k | 316k | 357k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (108%) | 1.10M | 656k | 443k | 213k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |

## Levels 350–400

Best safe XP: Hero Fortress (2.25M). Best safe profit: Iksupan (1.41M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (37%) | 2.25M | 1.19M | 155k | 1.03M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (40%) | 2.03M | 1.58M | 169k | 1.41M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (33%) | 1.41M | 689k | 134k | 555k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (24%) | 935k | 479k | 69k | 410k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (16%) | 925k | 665k | 74k | 591k | 3.3 | Stonerefiner 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (79%) | 2.71M | 1.76M | 350k | 1.41M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (56%) | 2.42M | 1.02M | 256k | 768k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (64%) | 2.04M | 1.08M | 328k | 749k | 1.1 | Gazer Spectre 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (272%) | 5.54M | 2.21M | 1.09M | 1.12M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (134%) | 4.02M | 2.45M | 389k | 2.06M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (166%) | 3.86M | 1.95M | 502k | 1.45M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (139%) | 3.63M | 1.80M | 520k | 1.28M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (103%) | 3.44M | 1.71M | 369k | 1.34M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (89%) | 2.32M | 782k | 367k | 415k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (163%) | 2.13M | 954k | 371k | 583k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (141%) | 1.97M | 906k | 361k | 545k | 2.4 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (97%) | 1.77M | 847k | 373k | 474k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (94%) | 1.75M | 1.12M | 352k | 768k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 2: 798k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (93%) | 1.15M | 690k | 440k | 250k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |

## Levels 400–450

Best safe XP: Hero Fortress (2.31M). Best safe profit: Iksupan (1.41M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (33%) | 2.31M | 1.22M | 152k | 1.06M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (59%) | 3.23M | 1.36M | 274k | 1.09M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (77%) | 3.09M | 2.31M | 239k | 2.07M | 3.1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (69%) | 2.75M | 1.79M | 341k | 1.45M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (79%) | 2.37M | 800k | 361k | 439k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (79%) | 1.68M | 1.01M | 357k | 656k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (122%) | 4.28M | 2.04M | 417k | 1.62M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (119%) | 3.92M | 1.97M | 370k | 1.60M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (160%) | 3.39M | 2.09M | 477k | 1.61M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (115%) | 3.02M | 1.82M | 455k | 1.37M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (199%) | 2.82M | 1.61M | 981k | 633k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (173%) | 2.74M | 1.63M | 409k | 1.22M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (128%) | 2.44M | 1.40M | 410k | 994k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (98%) | 1.97M | 1.34M | 359k | 985k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (120%) | 1.88M | 1.05M | 370k | 679k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (116%) | 1.60M | 1.05M | 380k | 671k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (110%) | 220k | 133k | 508k | -375k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Hero Fortress (2.34M). Best safe profit: Iksupan (1.65M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (29%) | 2.34M | 1.24M | 144k | 1.09M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (53%) | 3.36M | 1.42M | 268k | 1.15M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (69%) | 3.09M | 2.31M | 232k | 2.08M | 3.1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (62%) | 2.86M | 1.86M | 331k | 1.53M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (71%) | 2.46M | 830k | 356k | 474k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (71%) | 1.72M | 1.04M | 352k | 684k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (109%) | 4.36M | 2.08M | 408k | 1.67M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (106%) | 4.04M | 2.03M | 362k | 1.67M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (143%) | 3.45M | 2.12M | 461k | 1.66M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (103%) | 3.12M | 1.89M | 446k | 1.44M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (178%) | 2.91M | 1.67M | 932k | 733k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (154%) | 2.79M | 1.65M | 398k | 1.26M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (115%) | 2.51M | 1.44M | 403k | 1.04M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (88%) | 2.06M | 1.41M | 357k | 1.05M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (108%) | 1.91M | 1.07M | 362k | 706k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (104%) | 1.61M | 1.06M | 369k | 687k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (99%) | 220k | 133k | 501k | -368k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Asura Mirror (2.59M). Best safe profit: Iksupan (1.65M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 2.59M | 1.09M | 241k | 854k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (62%) | 3.09M | 2.31M | 226k | 2.08M | 3.1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (79%) | 3.01M | 1.44M | 434k | 1.01M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (56%) | 2.89M | 1.88M | 324k | 1.56M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (64%) | 2.52M | 850k | 351k | 499k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (79%) | 2.08M | 1.42M | 348k | 1.07M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (64%) | 1.77M | 1.07M | 348k | 723k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (98%) | 4.51M | 2.15M | 399k | 1.75M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (96%) | 4.12M | 2.07M | 353k | 1.72M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (130%) | 3.58M | 2.20M | 453k | 1.75M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (93%) | 3.20M | 1.94M | 436k | 1.50M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (161%) | 3.02M | 1.73M | 887k | 839k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (139%) | 2.84M | 1.68M | 388k | 1.29M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (104%) | 2.59M | 1.49M | 397k | 1.10M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (97%) | 1.99M | 1.11M | 358k | 751k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (94%) | 1.68M | 1.10M | 365k | 736k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (89%) | 220k | 133k | 494k | -361k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Asura Mirror (2.67M). Best safe profit: Iksupan (1.67M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 2.67M | 1.13M | 238k | 891k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (75%) | 4.40M | 2.18M | 344k | 1.84M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (72%) | 3.10M | 1.49M | 427k | 1.06M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (57%) | 3.09M | 2.31M | 221k | 2.09M | 3.1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (51%) | 2.96M | 1.93M | 320k | 1.61M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (72%) | 2.18M | 1.49M | 346k | 1.14M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (58%) | 1.85M | 1.12M | 346k | 770k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (90%) | 4.59M | 2.19M | 392k | 1.80M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (88%) | 4.23M | 2.12M | 345k | 1.78M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (118%) | 3.64M | 2.24M | 438k | 1.80M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (85%) | 3.28M | 1.98M | 427k | 1.56M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (147%) | 3.10M | 1.77M | 831k | 939k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (127%) | 2.90M | 1.72M | 379k | 1.34M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (95%) | 2.64M | 1.52M | 390k | 1.13M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (89%) | 2.00M | 1.12M | 350k | 766k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (86%) | 1.71M | 1.12M | 358k | 761k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (81%) | 220k | 133k | 488k | -355k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Asura Mirror (3.47M). Best safe profit: Iksupan (1.67M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.47M | 1.47M | 255k | 1.21M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (69%) | 4.50M | 2.24M | 338k | 1.90M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (75%) | 3.80M | 2.05M | 339k | 1.71M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (78%) | 3.35M | 2.02M | 420k | 1.60M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 3.17M | 1.52M | 421k | 1.10M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (52%) | 3.09M | 2.31M | 218k | 2.09M | 3.1 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (66%) | 2.19M | 1.50M | 340k | 1.16M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (54%) | 1.85M | 1.12M | 341k | 777k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (79%) | 1.75M | 1.14M | 354k | 790k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (75%) | 220k | 133k | 484k | -351k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (82%) | 4.70M | 2.24M | 386k | 1.86M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (81%) | 4.28M | 2.15M | 339k | 1.81M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (109%) | 3.76M | 2.31M | 435k | 1.88M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (145%) | 3.75M | 2.14M | 1.06M | 1.09M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (92%) | 3.22M | 1.80M | 445k | 1.35M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (117%) | 2.94M | 1.74M | 373k | 1.37M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (87%) | 2.68M | 1.55M | 384k | 1.16M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Asura Mirror (3.95M). Best safe profit: Iksupan (1.67M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 3.95M | 1.67M | 246k | 1.42M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (76%) | 4.77M | 2.27M | 380k | 1.89M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (64%) | 4.50M | 2.24M | 331k | 1.91M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (75%) | 4.35M | 2.18M | 334k | 1.85M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (77%) | 4.13M | 2.05M | 452k | 1.59M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (70%) | 3.81M | 2.06M | 332k | 1.73M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (72%) | 3.43M | 2.07M | 415k | 1.66M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (61%) | 3.23M | 1.55M | 415k | 1.13M | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (71%) | 3.22M | 2.19M | 407k | 1.79M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (60%) | 2.85M | 1.72M | 379k | 1.34M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (73%) | 1.79M | 1.17M | 351k | 820k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (69%) | 220k | 133k | 480k | -347k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (134%) | 3.84M | 2.20M | 1.02M | 1.17M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (101%) | 3.80M | 2.34M | 425k | 1.91M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (85%) | 3.29M | 1.84M | 439k | 1.40M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (108%) | 2.98M | 1.77M | 366k | 1.40M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (81%) | 2.74M | 1.58M | 380k | 1.20M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Asura Mirror (4.05M). Best safe profit: Iksupan (1.67M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 4.05M | 1.71M | 239k | 1.47M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (75%) | 5.35M | 3.26M | 350k | 2.91M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (80%) | 4.94M | 2.48M | 344k | 2.14M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (71%) | 4.89M | 2.33M | 375k | 1.96M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | 4.55M | 2.26M | 322k | 1.94M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (71%) | 4.20M | 2.08M | 442k | 1.64M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (65%) | 3.86M | 2.08M | 325k | 1.76M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (67%) | 3.49M | 2.11M | 405k | 1.70M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (79%) | 3.34M | 1.86M | 429k | 1.43M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (66%) | 3.31M | 2.26M | 401k | 1.86M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (56%) | 2.93M | 1.77M | 375k | 1.40M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (75%) | 2.79M | 1.60M | 373k | 1.23M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (68%) | 1.82M | 1.19M | 344k | 845k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (64%) | 220k | 133k | 474k | -342k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (125%) | 3.95M | 2.25M | 971k | 1.28M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (94%) | 3.85M | 2.37M | 413k | 1.96M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (101%) | 3.02M | 1.79M | 359k | 1.43M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Asura Mirror (4.15M). Best safe profit: Roshamuul (1.75M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (73%) | 5.67M | 3.45M | 401k | 3.05M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (77%) | 5.12M | 3.17M | 245k | 2.92M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (75%) | 5.04M | 2.53M | 338k | 2.19M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (66%) | 4.97M | 2.37M | 369k | 2.00M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (55%) | 4.65M | 2.31M | 316k | 1.99M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (80%) | 4.57M | 2.31M | 412k | 1.90M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 4.31M | 2.13M | 436k | 1.70M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (63%) | 3.57M | 2.16M | 400k | 1.76M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (74%) | 3.41M | 1.91M | 425k | 1.48M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (62%) | 3.34M | 2.28M | 395k | 1.88M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (52%) | 3.00M | 1.81M | 372k | 1.44M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (70%) | 2.84M | 1.64M | 370k | 1.27M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (63%) | 1.82M | 1.19M | 339k | 855k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (60%) | 220k | 133k | 471k | -338k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (117%) | 4.03M | 2.30M | 930k | 1.37M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (88%) | 3.97M | 2.44M | 410k | 2.03M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (94%) | 3.05M | 1.81M | 352k | 1.46M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Asura Mirror (4.54M). Best safe profit: Were Lions (2.39M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (69%) | 5.75M | 3.50M | 394k | 3.11M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (72%) | 5.62M | 2.68M | 366k | 2.31M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (72%) | 5.12M | 3.17M | 240k | 2.93M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (70%) | 5.10M | 2.56M | 332k | 2.23M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (52%) | 4.66M | 2.31M | 311k | 2.00M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (244%) | 6.54M | 4.15M | 2.55M | 1.60M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (199%) | 5.90M | 3.61M | 1.50M | 2.10M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (279%) | 5.43M | 4.32M | 3.48M | 839k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 878k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (242%) | 4.29M | 2.36M | 3.22M | -859k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -262k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (259%) | 3.92M | 2.65M | 2.74M | -93k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 40k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (206%) | 3.78M | 2.20M | 1.24M | 962k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (208%) | 2.53M | 1.28M | 2.55M | -1.26M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -428k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (120%) | 2.16M | 349k | 508k | -159k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (222%) | 2.13M | 1.34M | 1.52M | -177k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (265%) | 1.69M | 899k | 1.89M | -990k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Asura Mirror (4.57M). Best safe profit: Were Lions (2.43M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (65%) | 5.80M | 3.53M | 386k | 3.14M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (68%) | 5.67M | 2.70M | 361k | 2.34M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (68%) | 5.59M | 2.80M | 336k | 2.47M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 5.32M | 2.63M | 493k | 2.14M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (68%) | 5.12M | 3.17M | 236k | 2.93M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (230%) | 6.66M | 4.23M | 2.51M | 1.71M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (187%) | 6.02M | 3.68M | 1.47M | 2.21M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (263%) | 5.53M | 4.40M | 3.44M | 963k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 993k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (228%) | 4.37M | 2.41M | 3.18M | -774k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -201k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (244%) | 3.99M | 2.70M | 2.70M | -5k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 118k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (194%) | 3.83M | 2.23M | 1.20M | 1.03M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (123%) | 3.39M | 548k | 804k | -256k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -147k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (196%) | 2.59M | 1.31M | 2.52M | -1.21M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -386k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (210%) | 2.17M | 1.37M | 1.49M | -119k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (250%) | 1.71M | 912k | 1.85M | -934k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Asura Mirror (5.04M). Best safe profit: Were Lions (2.61M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (61%) | 6.10M | 3.71M | 397k | 3.31M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (64%) | 5.92M | 2.82M | 367k | 2.45M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (64%) | 5.82M | 2.92M | 343k | 2.58M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (52%) | 5.64M | 2.80M | 374k | 2.43M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (63%) | 5.54M | 2.74M | 502k | 2.24M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (218%) | 6.85M | 4.35M | 2.52M | 1.83M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (177%) | 6.20M | 3.79M | 1.47M | 2.32M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (248%) | 5.69M | 4.53M | 3.44M | 1.08M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 1.10M/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (216%) | 4.48M | 2.47M | 3.17M | -701k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -146k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (231%) | 4.09M | 2.77M | 2.69M | 72k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 189k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (183%) | 3.96M | 2.31M | 1.20M | 1.10M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (116%) | 3.48M | 561k | 782k | -222k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -137k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (186%) | 2.64M | 1.34M | 2.49M | -1.15M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -346k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (198%) | 2.22M | 1.40M | 1.47M | -68k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (237%) | 1.75M | 932k | 1.83M | -894k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Asura Mirror (5.14M). Best safe profit: Were Lions (2.61M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (62%) | 6.23M | 3.13M | 385k | 2.74M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (58%) | 6.16M | 3.75M | 390k | 3.36M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (61%) | 6.08M | 2.90M | 363k | 2.53M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (60%) | 5.58M | 2.76M | 494k | 2.27M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (61%) | 5.43M | 3.36M | 245k | 3.11M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (207%) | 6.98M | 4.43M | 2.49M | 1.94M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (168%) | 6.31M | 3.86M | 1.43M | 2.42M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (236%) | 5.80M | 4.61M | 3.41M | 1.21M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (205%) | 4.57M | 2.51M | 3.13M | -619k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -92k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (219%) | 4.16M | 2.82M | 2.66M | 159k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 266k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (174%) | 3.99M | 2.33M | 1.16M | 1.17M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (110%) | 3.54M | 571k | 745k | -174k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -126k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (176%) | 2.69M | 1.37M | 2.45M | -1.09M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -299k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (188%) | 2.25M | 1.42M | 1.43M | -9k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (224%) | 1.78M | 951k | 1.80M | -849k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Asura Mirror (5.21M). Best safe profit: Were Lions (2.61M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (59%) | 6.35M | 3.19M | 379k | 2.81M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (55%) | 6.27M | 3.82M | 385k | 3.43M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (58%) | 6.13M | 2.92M | 357k | 2.56M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (57%) | 5.65M | 2.80M | 487k | 2.31M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (58%) | 5.43M | 3.36M | 241k | 3.12M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (197%) | 7.09M | 4.50M | 2.45M | 2.05M | 5.6 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (160%) | 6.43M | 3.93M | 1.40M | 2.53M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (224%) | 5.89M | 4.68M | 3.35M | 1.33M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (176%) | 5.75M | 3.35M | 1.86M | 1.49M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (195%) | 4.67M | 2.57M | 3.11M | -539k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -33k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (208%) | 4.23M | 2.86M | 2.61M | 247k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 346k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (105%) | 3.60M | 581k | 710k | -129k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (168%) | 2.75M | 1.39M | 2.42M | -1.03M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -253k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (179%) | 2.30M | 1.45M | 1.40M | 47k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (214%) | 1.81M | 965k | 1.76M | -797k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells and the 15.25 vocation changes (Forked Glacier, Forked Thorns, stances, staffs).
- Canary (open-source server): spawns, monster attacks and resistances, spell damage formulas.
- tibiamaps.io for the links.
