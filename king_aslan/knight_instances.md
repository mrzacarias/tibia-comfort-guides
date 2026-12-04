# King Aslan instanced hunts: knight (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo knight makes in each one, 50 levels at a time, with the same model as the [public knight guides](../README.md), calibrated on one tested hunt (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical knight handles safely: 50: 167k (Cyclop Edron); 100: 599k (Ravenous Lava Lurker); 150: 1.32M (Hero Fortress); 200: 1.64M (Hero Fortress); 250: 1.69M (Hero Fortress); 300: 1.77M (Hero Fortress); 400: 2.03M (Asura Mirror); 500: 3.49M (Asura Mirror); 600: 3.62M (Asura Mirror); 800: 4.37M (Asura Mirror); 1000: 5.72M (Winter Court).
- **Danger:** many instances hit harder than the typical knight of their bracket can take. They stay in the tables, marked **Hard** or **Deadly**: a stronger set, protection imbuements, more levels or a team make them work.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: `exori gran` > `exori scu` > `exori min`. Below level 90 (no `exori gran` yet) `exori` takes its turns.
  - One monster: `exori ico scu` > `exori gran ico`.
  - Healing: `exura ico` at 90% health, `exura gran ico` at 70%, great health potion at 50%, great mana potion at 60% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Blood Rage (`utito tempo`) is not in the numbers.** In the tested Hero hunt it gave about **15% more kills and raw XP** and **about 25% more profit** (fights end sooner, so fewer spells and mana potions per kill), but **about 50% more healing**: you take 15% more damage. Turn it on while the healing is comfortable; switch to Protector (`utamo tempo`) when a box goes wrong.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on a real hunt:** the model's typical knight killed 2.3 times slower than a tested level 235 knight (the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 2.3 times the model's, as far as the respawn allows. Supplies per kill already matched.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is the public guides' typical knight: their gear and skill path below level 500, a bought level 500+ knight with an elemental sword matched to the monsters from 500. Kit: Basic Vampirism and two Basic Voids (helmet and weapon). Wheel of Destiny: Front Sweep augment I from 100, Combat Mastery from 300.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round: the 90th-percentile pull with every monster's strongest attacks landing in the same 2 seconds, as a share of your health. **Safe** is up to 40% (the public guides' limit), **Hard** up to 80%, **Deadly** above. It's a cautious number: real rounds rarely line every attack up.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical knight has none of the late-game defences (Wheel of Destiny defence perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit: a level 235 knight hunted the level 0 Hero instance.

- From level 0: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level 235, sword 91, 10 minutes, December 2026: 256 kills (Hero 98, Vicious Squire 95, Renegade Knight 37, Vile Grandmaster 24, Lich 2) = 1,526 an hour, **1.70M raw XP an hour** (the Hunt Analyser's raw XP is exactly the kills times TibiaWiki's experience), 234k supplies and 288k healing an hour; the loot was worth 124k at NPC prices in those 10 minutes (about 740k an hour; the Hunt Analyser said 800k with its own prices). The model before calibration, at 235: 668 kills, 728k raw XP, 110k supplies an hour. This hunt sets the 2.3 pace factor; the instance's level bracket (0–150) didn't stop a level 235 knight.
- **Hero Fortress with Blood Rage** (`utito tempo`), the same knight right after, 10 minutes: 305 kills = 1,760 an hour, **1.96M raw XP an hour**, 208k supplies and 433k healing an hour; the loot was worth 147k at NPC prices (about 845k an hour, profit about 640k against 510k without the stance). Raw XP per point of healing: 4.5, against 6.0 without it.

## Levels 50–100

Best safe XP: Cyclop Edron (167k). Best safe profit: Cyclop Edron (21k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (27%) | 167k | 51k | 30k | 21k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Hard (45%) | 379k | 0 | 125k | -125k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Deadly (1064%) | 826k | 511k | 1.06M | -552k | 4.0 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Deadly (124%) | 463k | 244k | 297k | -52k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Deadly (165%) | 385k | 276k | 75k | 201k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Deadly (101%) | 374k | 191k | 141k | 50k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (599k). Best safe profit: Cyclop Edron (27k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (21%) | 599k | 0 | 69k | -69k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (29%) | 269k | 82k | 71k | 11k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (66%) | 1.11M | 583k | 325k | 258k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (78%) | 553k | 397k | 102k | 296k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (57%) | 534k | 274k | 149k | 124k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Deadly (532%) | 2.00M | 1.24M | 1.12M | 119k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

No numbers here: Gazer Spectre.

## Levels 150–200

Best safe XP: Hero Fortress (1.32M). Best safe profit: Hero Fortress (399k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (40%) | 1.32M | 695k | 296k | 399k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (36%) | 626k | 321k | 130k | 191k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (27%) | 574k | 0 | 159k | -159k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -34k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (18%) | 305k | 93k | 63k | 30k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (79%) | 882k | 380k | 211k | 170k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 213k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (50%) | 630k | 452k | 87k | 366k | 3.3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (198%) | 1.63M | 1.22M | 682k | 542k | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (221%) | 935k | 505k | 1.05M | -543k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -300k/h |

No numbers here: Burster Spectre.

## Levels 200–250

Best safe XP: Hero Fortress (1.64M). Best safe profit: Hero Fortress (599k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (38%) | 1.64M | 865k | 266k | 599k | 4.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Safe (37%) | 753k | 541k | 74k | 467k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (39%) | 728k | 373k | 115k | 258k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (20%) | 488k | 0 | 89k | -89k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -19k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (13%) | 351k | 107k | 59k | 48k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (59%) | 994k | 429k | 197k | 232k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 268k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (148%) | 1.83M | 1.37M | 629k | 740k | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (166%) | 1.08M | 585k | 1.02M | -431k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -227k/h |

No numbers here: Burster Spectre.

## Levels 250–300

Best safe XP: Hero Fortress (1.69M). Best safe profit: Iksupan (934k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (34%) | 1.69M | 890k | 247k | 643k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (40%) | 1.58M | 1.23M | 295k | 934k | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Safe (30%) | 753k | 541k | 71k | 470k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (31%) | 737k | 377k | 107k | 271k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (8%) | 512k | 0 | 13k | -13k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (59%) | 1.66M | 699k | 314k | 386k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (47%) | 1.01M | 437k | 186k | 251k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 290k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (320%) | 4.20M | 1.68M | 2.58M | -898k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -662k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (157%) | 3.13M | 1.55M | 1.29M | 255k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (113%) | 2.17M | 1.08M | 857k | 218k | 2.3 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (95%) | 1.83M | 1.19M | 740k | 451k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (256%) | 1.63M | 989k | 693k | 296k | 2.8 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (156%) | 1.62M | 1.03M | 386k | 648k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (143%) | 1.52M | 771k | 2.06M | -1.29M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -602k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (128%) | 1.39M | 834k | 614k | 221k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (86%) | 1.28M | 431k | 583k | -152k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (89%) | 946k | 454k | 586k | -132k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (176%) | 940k | 421k | 723k | -302k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (137%) | 254k | 130k | 1.30M | -1.17M | 2.0 | **more than one potion a second: not huntable like this**; Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; takes 43% of physical damage: an elemental weapon helps |

## Levels 300–350

Best safe XP: Hero Fortress (1.77M). Best safe profit: Iksupan (1.01M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (28%) | 1.77M | 935k | 223k | 712k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (33%) | 1.64M | 1.28M | 268k | 1.01M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (39%) | 1.04M | 449k | 162k | 287k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 332k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Safe (25%) | 753k | 541k | 64k | 477k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (26%) | 750k | 384k | 94k | 290k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (7%) | 568k | 0 | 5k | -5k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (59%) | 2.58M | 1.09M | 465k | 625k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (79%) | 2.00M | 1.30M | 683k | 619k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (72%) | 1.42M | 478k | 545k | -67k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (74%) | 1.06M | 509k | 547k | -38k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (266%) | 4.50M | 1.80M | 2.46M | -664k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -497k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (131%) | 3.43M | 1.70M | 1.24M | 464k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (223%) | 3.27M | 1.99M | 1.17M | 817k | 3.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (94%) | 2.39M | 1.18M | 804k | 381k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (130%) | 1.75M | 1.12M | 339k | 776k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (119%) | 1.67M | 846k | 2.00M | -1.15M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -531k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (106%) | 1.54M | 926k | 576k | 349k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (147%) | 1.04M | 466k | 687k | -220k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (107%) | 27k | 14k | 286k | -273k | 2.0 | Gazer Spectre 47%, Ripper Spectre 26%, Arachnophobica 20%; takes 36% of physical damage: an elemental weapon helps |

## Levels 350–400

Best safe XP: Hero Fortress (1.93M). Best safe profit: Iksupan (1.14M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (24%) | 1.93M | 1.01M | 222k | 793k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (28%) | 1.81M | 1.41M | 270k | 1.14M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (39%) | 1.31M | 640k | 183k | 458k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Safe (21%) | 833k | 598k | 72k | 526k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (22%) | 830k | 425k | 103k | 323k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (6%) | 618k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (51%) | 2.76M | 1.17M | 454k | 712k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (68%) | 2.19M | 1.42M | 671k | 751k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (61%) | 1.51M | 510k | 520k | -10k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (64%) | 1.15M | 554k | 530k | 24k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (228%) | 4.86M | 1.94M | 2.45M | -515k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -382k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (112%) | 3.71M | 1.84M | 1.23M | 606k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (191%) | 3.53M | 2.15M | 1.17M | 981k | 3.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (81%) | 2.53M | 1.25M | 779k | 475k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (112%) | 1.93M | 1.24M | 344k | 891k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (102%) | 1.81M | 917k | 2.02M | -1.10M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -488k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (91%) | 1.65M | 993k | 557k | 437k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (126%) | 1.12M | 502k | 671k | -170k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (118%) | 125k | 61k | 1.46M | -1.40M | 2.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 19%; takes 33% of physical damage: an elemental weapon helps; most profit one group at a time: -1.24M/h |

## Levels 400–450

Best safe XP: Asura Mirror (2.03M). Best safe profit: Iksupan (1.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 2.03M | 859k | 277k | 581k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (21%) | 1.95M | 1.03M | 209k | 820k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (71%) | 2.69M | 1.34M | 758k | 578k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (59%) | 2.29M | 1.49M | 632k | 854k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (74%) | 2.28M | 1.71M | 481k | 1.23M | 3.1 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (69%) | 1.95M | 1.33M | 1.09M | 243k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (43%) | 1.31M | 793k | 326k | 467k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (64%) | 1.28M | 714k | 581k | 134k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (65%) | 1.01M | 658k | 666k | -7k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (124%) | 3.63M | 2.16M | 1.39M | 768k | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (98%) | 3.04M | 1.45M | 1.14M | 305k | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (112%) | 2.89M | 1.45M | 968k | 480k | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (107%) | 2.49M | 1.51M | 1.03M | 477k | 3.0 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (169%) | 2.37M | 1.46M | 1.41M | 45k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: 110k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (145%) | 2.03M | 1.16M | 1.99M | -825k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (95%) | 1.99M | 1.20M | 1.07M | 129k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 171k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (102%) | 1.54M | 887k | 725k | 162k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Asura Mirror (2.93M). Best safe profit: Iksupan (1.22M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 2.93M | 1.24M | 416k | 820k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (19%) | 1.96M | 1.04M | 200k | 835k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 1.37M | 827k | 299k | 528k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (63%) | 2.72M | 1.35M | 709k | 642k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (53%) | 2.40M | 1.56M | 600k | 958k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (66%) | 2.31M | 1.73M | 442k | 1.29M | 3.1 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (61%) | 1.99M | 1.36M | 1.04M | 320k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (57%) | 1.35M | 755k | 566k | 189k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (58%) | 1.06M | 694k | 650k | 43k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (110%) | 3.77M | 2.24M | 1.35M | 885k | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (87%) | 3.15M | 1.50M | 1.11M | 393k | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (99%) | 2.97M | 1.49M | 929k | 561k | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (95%) | 2.59M | 1.57M | 997k | 568k | 3.0 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (150%) | 2.46M | 1.51M | 1.38M | 135k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: 176k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (129%) | 2.13M | 1.22M | 1.96M | -738k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (84%) | 2.08M | 1.25M | 1.04M | 208k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 230k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (91%) | 1.61M | 926k | 702k | 224k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Asura Mirror (3.49M). Best safe profit: Iksupan (1.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 3.49M | 1.47M | 349k | 1.12M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 2.63M | 1.59M | 542k | 1.05M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (70%) | 4.63M | 2.29M | 882k | 1.41M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (70%) | 3.61M | 1.72M | 864k | 856k | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (51%) | 3.24M | 1.61M | 525k | 1.08M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (77%) | 2.97M | 1.79M | 782k | 1.01M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (51%) | 2.65M | 1.27M | 904k | 366k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit one group at a time: 395k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (42%) | 2.63M | 1.71M | 429k | 1.28M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (71%) | 2.48M | 1.50M | 873k | 623k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (48%) | 2.41M | 1.64M | 803k | 838k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (74%) | 1.98M | 1.14M | 538k | 605k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (45%) | 1.61M | 901k | 418k | 483k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (48%) | 1.31M | 858k | 500k | 358k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (93%) | 4.24M | 2.51M | 1.13M | 1.39M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (88%) | 3.77M | 1.89M | 800k | 1.09M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (125%) | 2.93M | 1.80M | 1.13M | 672k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (104%) | 2.61M | 1.49M | 1.57M | -74k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Asura Mirror (3.51M). Best safe profit: Iksupan (1.37M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (35%) | 3.51M | 1.48M | 339k | 1.14M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 2.72M | 1.64M | 517k | 1.12M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (38%) | 2.71M | 1.76M | 419k | 1.34M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 1.61M | 1.10M | 359k | 743k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (64%) | 4.71M | 2.33M | 844k | 1.49M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (80%) | 3.88M | 1.95M | 772k | 1.18M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (64%) | 3.70M | 1.76M | 834k | 931k | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (46%) | 3.25M | 1.61M | 484k | 1.13M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (70%) | 3.04M | 1.84M | 751k | 1.09M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (60%) | 2.69M | 1.36M | 1.64M | -281k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: 35k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (64%) | 2.56M | 1.54M | 845k | 696k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (67%) | 2.04M | 1.18M | 514k | 662k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (41%) | 1.63M | 911k | 383k | 528k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (44%) | 1.33M | 874k | 470k | 404k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (85%) | 4.38M | 2.60M | 1.10M | 1.50M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (114%) | 2.99M | 1.84M | 1.09M | 749k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (94%) | 2.70M | 1.54M | 1.54M | 5k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Asura Mirror (3.62M). Best safe profit: Roshamuul (1.43M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (32%) | 3.62M | 1.53M | 323k | 1.21M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (35%) | 2.82M | 1.84M | 402k | 1.43M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (34%) | 2.77M | 1.67M | 486k | 1.19M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 2.53M | 1.73M | 742k | 985k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 1.69M | 942k | 362k | 579k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 1.38M | 902k | 449k | 453k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (58%) | 4.77M | 2.36M | 801k | 1.56M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (78%) | 4.46M | 2.64M | 1.06M | 1.58M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (73%) | 3.99M | 2.00M | 744k | 1.26M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (59%) | 3.79M | 1.81M | 802k | 1.00M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (43%) | 3.35M | 1.66M | 457k | 1.20M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (64%) | 3.13M | 1.89M | 725k | 1.17M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (55%) | 2.73M | 1.38M | 1.59M | -211k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: 85k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (59%) | 2.64M | 1.59M | 821k | 768k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (62%) | 2.10M | 1.21M | 491k | 719k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (96%) | 3.19M | 1.82M | 1.77M | 48k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: 82k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (104%) | 3.08M | 1.90M | 1.07M | 830k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Asura Mirror (3.97M). Best safe profit: Were Lions (1.54M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 3.97M | 1.68M | 307k | 1.37M | 3.5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 3.37M | 1.67M | 418k | 1.26M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (31%) | 2.86M | 1.72M | 459k | 1.27M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (32%) | 2.84M | 1.84M | 388k | 1.46M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (39%) | 2.83M | 1.36M | 795k | 564k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (37%) | 2.61M | 1.78M | 712k | 1.07M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (35%) | 1.75M | 974k | 340k | 634k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 1.41M | 922k | 419k | 503k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (54%) | 4.96M | 2.46M | 778k | 1.68M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (72%) | 4.53M | 2.68M | 1.02M | 1.67M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (67%) | 4.06M | 2.04M | 707k | 1.33M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (54%) | 3.89M | 1.85M | 772k | 1.08M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (59%) | 3.20M | 1.93M | 690k | 1.24M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (54%) | 2.72M | 1.64M | 792k | 846k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (57%) | 2.17M | 1.25M | 467k | 781k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (90%) | 3.39M | 1.94M | 1.83M | 110k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: 166k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (96%) | 3.14M | 1.93M | 1.02M | 907k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Asura Mirror (4.03M). Best safe profit: Were Lions (1.87M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (35%) | 4.03M | 1.70M | 297k | 1.41M | 3.5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (36%) | 3.41M | 1.69M | 399k | 1.30M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (37%) | 2.99M | 1.44M | 784k | 652k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (29%) | 2.93M | 1.77M | 433k | 1.33M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (34%) | 2.67M | 1.82M | 680k | 1.14M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (32%) | 1.78M | 994k | 313k | 680k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 1.45M | 952k | 401k | 551k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (50%) | 5.01M | 2.48M | 736k | 1.75M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (67%) | 4.65M | 2.76M | 988k | 1.77M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (63%) | 4.14M | 2.08M | 675k | 1.40M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Hard (79%) | 4.14M | 2.56M | 476k | 2.09M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 3.98M | 1.90M | 742k | 1.16M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (55%) | 3.29M | 1.99M | 663k | 1.32M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (50%) | 2.79M | 1.68M | 764k | 916k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (53%) | 2.23M | 1.29M | 447k | 840k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (84%) | 3.47M | 1.98M | 1.79M | 196k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: 242k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (89%) | 3.23M | 1.98M | 998k | 986k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Asura Mirror (4.24M). Best safe profit: Were Lions (1.90M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.24M | 1.79M | 262k | 1.53M | 4.0 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (40%) | 3.77M | 1.27M | 663k | 606k | 2.0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (34%) | 3.58M | 1.78M | 382k | 1.39M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 3.23M | 2.20M | 894k | 1.31M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 3.16M | 1.76M | 823k | 938k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 3.12M | 1.88M | 464k | 1.42M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 2.62M | 1.72M | 1.01M | 711k | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (47%) | 5.10M | 2.53M | 698k | 1.83M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | 4.77M | 2.83M | 958k | 1.87M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (58%) | 4.25M | 2.13M | 646k | 1.49M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Hard (74%) | 4.15M | 2.57M | 431k | 2.13M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (47%) | 4.08M | 1.94M | 713k | 1.23M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (78%) | 3.57M | 2.04M | 1.75M | 286k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: 321k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (51%) | 3.37M | 2.03M | 633k | 1.40M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (47%) | 2.84M | 1.71M | 729k | 984k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (49%) | 2.31M | 1.33M | 426k | 902k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (83%) | 3.29M | 2.03M | 963k | 1.06M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Asura Mirror (4.37M). Best safe profit: Were Lions (1.91M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.37M | 1.85M | 246k | 1.60M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (68%) | 5.25M | 3.12M | 1.03M | 2.08M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (44%) | 5.16M | 2.55M | 655k | 1.90M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (79%) | 4.82M | 2.93M | 711k | 2.22M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.26M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (55%) | 4.35M | 2.18M | 614k | 1.57M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (175%) | 5.76M | 3.65M | 4.73M | -1.08M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -449k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (155%) | 5.38M | 3.29M | 2.86M | 433k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (254%) | 4.63M | 3.69M | 6.09M | -2.40M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -1.14M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (255%) | 4.24M | 2.87M | 3.80M | -927k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (218%) | 4.21M | 2.24M | 5.25M | -3.01M | 2.7 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.71M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (165%) | 3.88M | 1.97M | 3.78M | -1.81M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -825k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (90%) | 3.51M | 567k | 2.25M | -1.68M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -819k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (142%) | 2.99M | 1.74M | 2.05M | -307k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (159%) | 2.75M | 1.51M | 4.65M | -3.14M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.71M/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (152%) | 2.18M | 1.38M | 2.38M | -1.00M | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (5.25M). Best safe profit: Winter Court (1.98M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.25M | 2.60M | 616k | 1.98M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 4.40M | 1.86M | 237k | 1.62M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (64%) | 5.35M | 3.17M | 1.00M | 2.17M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | 4.91M | 2.99M | 680k | 2.31M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.35M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 4.42M | 2.22M | 582k | 1.63M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (165%) | 5.87M | 3.73M | 4.69M | -960k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -373k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (146%) | 5.51M | 3.37M | 2.83M | 540k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (210%) | 4.96M | 2.64M | 6.31M | -3.67M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.65M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (239%) | 4.74M | 3.77M | 6.05M | -2.28M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -1.07M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (240%) | 4.34M | 2.93M | 3.76M | -828k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (155%) | 3.97M | 2.02M | 3.75M | -1.73M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -768k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (85%) | 3.60M | 581k | 2.23M | -1.65M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -798k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (133%) | 3.05M | 1.78M | 2.02M | -241k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (149%) | 2.83M | 1.56M | 4.64M | -3.09M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.66M/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (143%) | 2.24M | 1.41M | 2.36M | -943k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (5.61M). Best safe profit: Winter Court (2.14M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 5.61M | 2.78M | 638k | 2.14M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 4.73M | 2.35M | 486k | 1.86M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (35%) | 4.71M | 1.99M | 245k | 1.74M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (61%) | 5.64M | 3.34M | 1.00M | 2.34M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (70%) | 5.21M | 3.17M | 694k | 2.48M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.52M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (80%) | 3.73M | 602k | 2.21M | -1.61M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -763k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (156%) | 6.12M | 3.88M | 4.69M | -801k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -277k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (137%) | 5.72M | 3.50M | 2.82M | 675k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (198%) | 5.12M | 2.73M | 6.31M | -3.59M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.59M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (225%) | 4.93M | 3.92M | 6.04M | -2.13M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -969k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (227%) | 4.50M | 3.05M | 3.76M | -714k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (146%) | 4.09M | 2.07M | 3.73M | -1.66M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -719k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (126%) | 3.16M | 1.84M | 2.02M | -172k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (141%) | 2.90M | 1.60M | 4.62M | -3.02M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.63M/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (135%) | 2.31M | 1.46M | 2.35M | -888k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (5.70M). Best safe profit: Winter Court (2.22M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 5.70M | 2.82M | 603k | 2.22M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (78%) | 7.08M | 2.83M | 1.60M | 1.23M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (57%) | 5.74M | 3.40M | 968k | 2.44M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (66%) | 5.28M | 3.21M | 656k | 2.56M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.62M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (51%) | 5.08M | 2.55M | 627k | 1.92M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (76%) | 3.82M | 616k | 2.18M | -1.56M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -728k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (147%) | 6.26M | 3.97M | 4.65M | -675k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -196k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (130%) | 5.86M | 3.58M | 2.79M | 792k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (187%) | 5.24M | 2.79M | 6.26M | -3.47M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.54M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (214%) | 5.06M | 4.03M | 6.02M | -1.99M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -888k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (215%) | 4.61M | 3.12M | 3.72M | -605k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (139%) | 4.19M | 2.13M | 3.69M | -1.57M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -666k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (119%) | 3.24M | 1.89M | 1.99M | -103k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (134%) | 2.98M | 1.64M | 4.59M | -2.95M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.57M/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (128%) | 2.37M | 1.50M | 2.32M | -823k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Winter Court (5.72M). Best safe profit: Winter Court (2.27M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (35%) | 5.72M | 2.83M | 556k | 2.27M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (40%) | 5.07M | 1.71M | 793k | 917k | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (74%) | 7.21M | 2.88M | 1.56M | 1.32M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (54%) | 5.91M | 3.50M | 943k | 2.56M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (63%) | 5.36M | 3.26M | 619k | 2.64M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.69M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (72%) | 3.91M | 630k | 2.15M | -1.52M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -690k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (140%) | 6.40M | 4.06M | 4.61M | -544k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -113k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (124%) | 6.00M | 3.67M | 2.76M | 912k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (178%) | 5.40M | 2.88M | 6.25M | -3.38M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.47M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (203%) | 5.19M | 4.13M | 5.98M | -1.85M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -814k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (204%) | 4.72M | 3.19M | 3.69M | -493k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (132%) | 4.29M | 2.18M | 3.65M | -1.47M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -613k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (113%) | 3.33M | 1.94M | 1.97M | -30k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (127%) | 3.05M | 1.68M | 4.55M | -2.87M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.51M/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (122%) | 2.43M | 1.53M | 2.29M | -757k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Gazer Spectre** (from level 0): no numbers below level 200: below it the typical knight can't kill its monsters: they take 15% of physical damage.
- **Burster Spectre** (from level 150): no numbers below level 500, where the typical knight gets an elemental sword: below it the typical knight can't kill its monsters: they take 0% of physical damage.
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells (June 2026 values).
- Canary (open-source server): spawns, monster attacks and resistances.
- tibiamaps.io for the links.
