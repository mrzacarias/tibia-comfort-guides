# King Aslan instanced hunts: druid (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo druid makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a druid and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical druid handles safely: 50: 268k (Cyclop Edron); 100: 1.70M (Ravenous Lava Lurker); 150: 1.90M (Hero Fortress); 200: 2.14M (Hero Fortress); 250: 2.17M (Hero Fortress); 300: 2.20M (Hero Fortress); 400: 3.22M (Gazer Spectre); 500: 3.73M (Summer Court); 600: 5.17M (Summer Court); 800: 6.03M (Nimmersatt's Dragons); 1000: 6.89M (Cobra Bastion).
- **Danger:** a druid has about a third of a knight's health, but `exura vita` heals most of it every second, and Danger counts that. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested druid hunted the Hero instance at about levels 215 to 227, where it shows as Safe (about 28% at 200).
- **Element presets:** the numbers use an **ice** macro. Where an instance's monsters take clearly more earth, the Notes say so: switch to an earth preset there (Forked Thorns `exevo fur tera`, Strong Terra Strike `exori gran tera`, stone shower rune). In the tested Hero hunts (Heroes take 90% ice, 50% earth) trading Forked Thorns for Strong Ice Wave gave 17% more kills and 28% fewer supplies per kill.
- **Positioning:** the numbers assume at most 4 monsters next to you (a half box against a wall holds 5, a corner box 3). Kiting (walking with the pull behind you) takes less damage than any box: use it where an instance shows as Hard.
- **The macro the numbers use** (King Aslan's macro helper, 5 attack slots):
  1. Eternal Winter (`exevo gran mas frigo`) on 6+ (from level 60), first.
  2. Forked Glacier (`exevo fur frigo`) on 1+ (from 90), first.
  3. Strong Ice Wave (`exevo gran frigo hur`) on 1+ (from 40), first; the tested druid had its Wheel of Destiny upgrade.
  4. Avalanche rune on 2+, second (64 gold each, counted in the supplies).
  5. Strong Ice Strike (`exori gran frigo`) on 1+ (from 80), fifth. Below 90, Ice Strike (`exori frigo`) on 1+ fills the free slot.
  - Stance: Elemental Synthesis (`utito dru`): 10% of your magic level added to ice and earth.
  - Healing: `exura` at 90% health, `exura gran` at 80%, `exura vita` at 60%; great mana potion at 70% mana, strong health potion at 50% health. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Staff shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a druid's supplies stay well below a knight's in the same instance.
- **No imbuements in the numbers** (as the tested hunts), no Magic Shield. A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.55 times slower than the tested druid at level ~220 to 227 (magic level 83) and 2.8 times slower at 300 (magic level 92), with the macro casting every 2 seconds, area looting, a dense private instance. The guide uses the average of the two, 2.67: kills, XP, loot and supplies per hour are 2.67 times the model's, as far as the respawn allows; supplies per kill are cut to 82%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical druid: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 and no imbuements (as the tested hunts). Spell damage uses Canary's formulas (King Aslan runs on Canary); Forked Glacier, too new for Canary, uses its TibiaWiki base power the same way; Strong Ice Wave's strength with the Wheel upgrade is fitted on the two tested hunts. Area spells hit the whole pull; Forked Glacier chains to 7 monsters.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura vita`) cast once a second; potions aren't counted, so they're extra margin. Where a third or more of the monsters paralyze you (asuras, furies and more), Danger takes the worst pull instead, one more monster joining it and no heal in between: paralyzed, you can't step back or out of the beams. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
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
- **Hero Fortress again**, the same druid right after, level ~220 to 227, 10.8 minutes, with Strong Ice Wave (and its Wheel upgrade) in Forked Thorns' place: 320 kills (Hero 134, Vicious Squire 109, Renegade Knight 47, Vile Grandmaster 27, Lich 3) = 1,770 an hour, **1.98M raw XP an hour**, 174k supplies (98 a kill) and 432k healing an hour; loot about 614k an hour at NPC prices. The model before calibration, at 222: 694 kills an hour and 131 gold of supplies a kill. This hunt sets the level-220 point of the pace and the supplies; the first one checks them.
- **Hero Fortress at level 300** (magic level 92), December 9, 12.9 minutes, the macro above: 443 kills (Hero 183, Vicious Squire 158, Renegade Knight 62, Vile Grandmaster 36, Lich 4) = 2,068 an hour, **2.31M raw XP an hour**, 204k supplies (98 a kill) and 425k healing an hour; loot about 800k an hour at NPC prices. The model before calibration, at 300: 738 kills an hour and 111 gold of supplies a kill. This hunt sets the level-300 point.
- For comparison, in the same instance: a level 214 to 225 sorcerer about 1.9M raw XP an hour with 82k supplies, a level 235 knight 1.70M (1.96M with Blood Rage) (the other guides).

## Levels 50–100

Best safe XP: Cyclop Edron (268k). Best safe profit: Cyclop Edron (30k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (37%) | 268k | 82k | 52k | 30k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (45%) | 563k | 405k | 75k | 330k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (41%) | 224k | 0 | 53k | -53k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (639%) | 1.94M | 1.20M | 744k | 458k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (85%) | 1.09M | 573k | 272k | 301k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (213%) | 733k | 387k | 523k | -136k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (137%) | 572k | 293k | 92k | 201k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.70M). Best safe profit: Stonerefiner (384k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (38%) | 1.70M | 0 | 367k | -367k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (23%) | 642k | 461k | 90k | 371k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (20%) | 314k | 96k | 47k | 49k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (52%) | 1.64M | 867k | 220k | 647k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (331%) | 2.76M | 1.71M | 449k | 1.26M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (103%) | 1.42M | 749k | 473k | 275k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (88%) | 683k | 350k | 77k | 273k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Best safe XP: Hero Fortress (1.90M). Best safe profit: Hero Fortress (809k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (37%) | 1.90M | 1.00M | 192k | 809k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (39%) | 1.21M | 590k | 196k | 394k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 415k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (17%) | 798k | 573k | 64k | 509k | 3.3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (27%) | 684k | 0 | 113k | -113k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (69%) | 1.68M | 889k | 425k | 464k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (62%) | 759k | 389k | 77k | 312k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (182%) | 2.73M | 1.47M | 523k | 948k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (95%) | 2.38M | 1.78M | 326k | 1.46M | 3.1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (258%) | 843k | 254k | 1.07M | -814k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 200–250

Best safe XP: Hero Fortress (2.14M). Best safe profit: Hero Fortress (950k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (28%) | 2.14M | 1.13M | 180k | 950k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (27%) | 1.29M | 631k | 160k | 471k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | 873k | 627k | 74k | 553k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (11%) | 421k | 128k | 31k | 98k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (74%) | 2.73M | 2.04M | 304k | 1.74M | 3.1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (53%) | 1.88M | 994k | 402k | 592k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (46%) | 860k | 440k | 75k | 365k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (126%) | 3.12M | 1.69M | 481k | 1.20M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (190%) | 989k | 298k | 873k | -575k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 250–300

Best safe XP: Hero Fortress (2.17M). Best safe profit: Iksupan (1.44M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (23%) | 2.17M | 1.14M | 176k | 966k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | 2.11M | 1.64M | 213k | 1.43M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | 1.32M | 642k | 151k | 491k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | 873k | 627k | 74k | 554k | 3.3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (71%) | 3.28M | 1.63M | 442k | 1.19M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (60%) | 2.73M | 2.04M | 292k | 1.75M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (61%) | 2.26M | 762k | 446k | 316k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (43%) | 1.88M | 994k | 390k | 604k | 1.1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 1.76M | 846k | 457k | 389k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (64%) | 1.11M | 664k | 540k | 124k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (300%) | 5.42M | 2.17M | 1.39M | 774k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (102%) | 3.91M | 2.38M | 462k | 1.92M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (155%) | 3.84M | 1.94M | 632k | 1.31M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (111%) | 3.48M | 1.72M | 612k | 1.11M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (103%) | 2.44M | 1.01M | 297k | 718k | 1.8 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (145%) | 2.08M | 932k | 447k | 484k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (161%) | 1.65M | 1.05M | 373k | 678k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (122%) | 1.61M | 1.05M | 347k | 699k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (106%) | 1.46M | 674k | 379k | 295k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Best safe XP: Hero Fortress (2.20M). Best safe profit: Iksupan (1.51M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | 2.20M | 1.16M | 169k | 992k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (29%) | 2.19M | 1.70M | 203k | 1.50M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (37%) | 2.07M | 1.09M | 389k | 704k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (18%) | 1.37M | 666k | 148k | 517k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (32%) | 879k | 450k | 67k | 383k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (70%) | 3.90M | 1.94M | 441k | 1.49M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 2.79M | 1.34M | 550k | 789k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (51%) | 2.77M | 2.07M | 285k | 1.79M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (52%) | 2.31M | 778k | 438k | 341k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (54%) | 1.14M | 684k | 527k | 157k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (252%) | 5.53M | 2.21M | 1.32M | 893k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (84%) | 3.99M | 2.43M | 447k | 1.98M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (130%) | 3.85M | 1.94M | 594k | 1.35M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (92%) | 3.60M | 1.78M | 596k | 1.19M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (96%) | 3.20M | 1.33M | 325k | 1.01M | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (121%) | 2.15M | 962k | 438k | 524k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (136%) | 1.67M | 1.07M | 362k | 708k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (103%) | 1.65M | 1.07M | 337k | 735k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (88%) | 1.53M | 702k | 374k | 328k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Best safe XP: Iksupan (2.39M). Best safe profit: Iksupan (1.66M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (25%) | 2.39M | 1.86M | 214k | 1.65M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (17%) | 2.35M | 1.24M | 180k | 1.06M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (32%) | 2.13M | 1.12M | 389k | 734k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.45M | 708k | 156k | 552k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (71%) | 4.19M | 2.55M | 446k | 2.11M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | 4.18M | 2.07M | 448k | 1.63M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (78%) | 3.79M | 1.88M | 594k | 1.28M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (70%) | 3.47M | 1.87M | 452k | 1.42M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (44%) | 3.03M | 2.27M | 294k | 1.98M | 3.1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (55%) | 2.90M | 1.39M | 548k | 844k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (45%) | 2.42M | 816k | 436k | 380k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (75%) | 1.60M | 735k | 372k | 363k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (47%) | 1.20M | 719k | 523k | 197k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (216%) | 5.78M | 2.31M | 1.30M | 1.01M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (111%) | 4.03M | 2.04M | 593k | 1.44M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (86%) | 3.89M | 1.62M | 337k | 1.28M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (103%) | 2.22M | 995k | 434k | 561k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (118%) | 1.83M | 1.17M | 418k | 750k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 2: 786k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (89%) | 1.77M | 1.15M | 344k | 806k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Best safe XP: Gazer Spectre (3.22M). Best safe profit: Were Lions (2.13M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 1.75M | 1.06M | 424k | 633k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (71%) | 4.47M | 2.13M | 493k | 1.63M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (62%) | 4.37M | 2.66M | 439k | 2.22M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (51%) | 4.32M | 2.14M | 437k | 1.71M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (69%) | 4.09M | 2.05M | 433k | 1.62M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (76%) | 4.03M | 1.68M | 327k | 1.35M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 3.84M | 1.90M | 576k | 1.33M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 3.52M | 1.90M | 438k | 1.46M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (78%) | 2.54M | 1.46M | 485k | 979k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (49%) | 2.05M | 1.40M | 426k | 975k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (70%) | 1.96M | 1.09M | 440k | 654k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (66%) | 1.67M | 1.10M | 449k | 647k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (60%) | 230k | 139k | 603k | -465k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (110%) | 3.54M | 2.18M | 559k | 1.62M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (151%) | 3.15M | 1.90M | 534k | 1.37M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (145%) | 2.95M | 1.68M | 1.11M | 573k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: 600k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (122%) | 2.86M | 1.70M | 479k | 1.22M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Gazer Spectre (3.22M). Best safe profit: Were Lions (2.14M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 1.79M | 1.08M | 418k | 663k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (72%) | 4.77M | 2.95M | 342k | 2.61M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (62%) | 4.55M | 2.17M | 482k | 1.69M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (54%) | 4.48M | 2.72M | 427k | 2.30M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (45%) | 4.33M | 2.15M | 423k | 1.73M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (60%) | 4.22M | 2.12M | 424k | 1.69M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (68%) | 4.12M | 1.72M | 319k | 1.40M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (59%) | 3.97M | 1.97M | 564k | 1.40M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (69%) | 2.62M | 1.51M | 477k | 1.03M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (44%) | 2.15M | 1.47M | 424k | 1.05M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (61%) | 2.00M | 1.11M | 430k | 684k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (58%) | 1.68M | 1.10M | 436k | 665k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (52%) | 230k | 139k | 595k | -457k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (97%) | 3.60M | 2.21M | 540k | 1.67M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (135%) | 3.25M | 1.97M | 523k | 1.44M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (128%) | 3.04M | 1.74M | 1.05M | 685k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (108%) | 2.91M | 1.73M | 466k | 1.26M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Summer Court (3.73M). Best safe profit: Were Lions (2.17M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.77M | 1.67M | 467k | 1.21M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 2.17M | 1.48M | 413k | 1.06M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (67%) | 4.82M | 2.98M | 330k | 2.65M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (63%) | 4.78M | 2.40M | 434k | 1.96M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 4.71M | 2.24M | 472k | 1.77M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (48%) | 4.58M | 2.79M | 416k | 2.37M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (76%) | 4.36M | 2.21M | 545k | 1.66M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (61%) | 4.20M | 1.75M | 311k | 1.44M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (52%) | 4.10M | 2.03M | 550k | 1.48M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (61%) | 2.70M | 1.56M | 470k | 1.09M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (54%) | 2.07M | 1.16M | 425k | 731k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (51%) | 1.75M | 1.15M | 432k | 716k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (46%) | 230k | 139k | 587k | -449k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (87%) | 3.73M | 2.29M | 531k | 1.76M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (122%) | 3.34M | 2.02M | 512k | 1.51M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (115%) | 3.15M | 1.80M | 998k | 802k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (97%) | 2.96M | 1.75M | 454k | 1.30M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Summer Court (4.59M). Best safe profit: Were Lions (2.22M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.59M | 2.28M | 405k | 1.87M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 2.87M | 1.73M | 463k | 1.27M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 2.28M | 1.55M | 411k | 1.14M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (50%) | 5.24M | 3.19M | 423k | 2.77M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (57%) | 4.90M | 2.46M | 424k | 2.04M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (60%) | 4.87M | 3.01M | 321k | 2.69M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 4.79M | 2.28M | 464k | 1.82M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (68%) | 4.44M | 2.25M | 528k | 1.72M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (56%) | 4.28M | 1.78M | 306k | 1.48M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (78%) | 3.79M | 2.33M | 515k | 1.82M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (55%) | 2.76M | 1.59M | 461k | 1.13M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 2.08M | 1.16M | 415k | 748k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (46%) | 1.78M | 1.17M | 423k | 744k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (41%) | 230k | 139k | 580k | -441k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (114%) | 3.83M | 2.19M | 1.21M | 982k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (111%) | 3.42M | 2.07M | 501k | 1.57M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (87%) | 3.02M | 1.79M | 445k | 1.35M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Summer Court (5.17M). Best safe profit: Prison -3 (2.48M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 5.17M | 2.57M | 458k | 2.11M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 4.72M | 2.88M | 398k | 2.48M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.30M | 2.25M | 490k | 1.76M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 2.91M | 1.76M | 455k | 1.30M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | 230k | 139k | 575k | -436k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 5.46M | 2.60M | 460k | 2.14M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (55%) | 5.07M | 3.14M | 313k | 2.82M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 4.98M | 2.50M | 416k | 2.08M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (62%) | 4.61M | 2.33M | 523k | 1.81M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (51%) | 4.28M | 1.78M | 301k | 1.48M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (71%) | 3.92M | 2.41M | 511k | 1.90M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (54%) | 3.36M | 1.87M | 528k | 1.34M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (80%) | 3.06M | 1.82M | 437k | 1.38M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (50%) | 2.80M | 1.61M | 455k | 1.16M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (41%) | 1.82M | 1.19M | 419k | 775k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (104%) | 3.92M | 2.24M | 1.16M | 1.08M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (102%) | 3.49M | 2.11M | 493k | 1.62M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Summer Court (5.17M). Best safe profit: Prison -3 (2.54M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (34%) | 5.17M | 2.57M | 449k | 2.12M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (35%) | 4.82M | 2.93M | 392k | 2.54M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 4.53M | 2.28M | 391k | 1.88M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.35M | 2.29M | 483k | 1.81M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 3.15M | 1.90M | 441k | 1.46M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 2.20M | 1.23M | 409k | 820k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 1.86M | 1.22M | 415k | 806k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 230k | 139k | 570k | -431k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 5.55M | 2.64M | 451k | 2.19M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 5.25M | 3.25M | 302k | 2.95M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (57%) | 4.71M | 2.38M | 515k | 1.87M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (48%) | 4.34M | 1.81M | 298k | 1.51M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (66%) | 3.97M | 2.44M | 499k | 1.94M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (73%) | 3.11M | 1.84M | 429k | 1.41M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (45%) | 2.86M | 1.65M | 450k | 1.20M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (96%) | 4.01M | 2.29M | 1.12M | 1.17M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (94%) | 3.58M | 2.16M | 488k | 1.68M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Prison -3 (5.58M). Best safe profit: Prison -3 (3.00M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 5.58M | 3.40M | 400k | 3.00M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (32%) | 5.29M | 2.63M | 438k | 2.19M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 5.10M | 2.43M | 443k | 1.99M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (36%) | 4.64M | 2.33M | 384k | 1.95M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 4.53M | 2.81M | 253k | 2.55M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (35%) | 4.38M | 2.17M | 507k | 1.66M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 3.46M | 2.36M | 476k | 1.88M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 3.33M | 2.01M | 423k | 1.59M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 2.21M | 1.23M | 401k | 834k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 1.89M | 1.24M | 408k | 833k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (32%) | 230k | 139k | 564k | -425k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (52%) | 4.76M | 2.41M | 499k | 1.91M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (60%) | 4.02M | 2.47M | 484k | 1.99M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (67%) | 3.15M | 1.87M | 421k | 1.45M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (42%) | 2.91M | 1.67M | 442k | 1.23M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (88%) | 4.12M | 2.35M | 1.06M | 1.29M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (88%) | 3.64M | 2.20M | 476k | 1.72M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Prison -3 (5.91M). Best safe profit: Prison -3 (3.14M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 5.91M | 3.60M | 460k | 3.14M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.34M | 2.64M | 576k | 2.07M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (30%) | 5.31M | 2.64M | 430k | 2.21M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | 5.29M | 3.27M | 285k | 2.99M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.26M | 2.64M | 395k | 2.24M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 5.23M | 1.76M | 489k | 1.27M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 5.19M | 2.47M | 436k | 2.04M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 4.30M | 2.94M | 491k | 2.45M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 3.39M | 2.05M | 419k | 1.63M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 2.97M | 1.71M | 438k | 1.27M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (34%) | 2.29M | 1.28M | 399k | 881k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (32%) | 1.90M | 1.24M | 401k | 844k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (30%) | 230k | 139k | 559k | -420k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (56%) | 4.14M | 2.54M | 481k | 2.06M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | 3.18M | 1.89M | 413k | 1.47M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (82%) | 4.20M | 2.40M | 1.01M | 1.39M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (82%) | 3.72M | 2.25M | 471k | 1.78M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Nimmersatt's Dragons (6.03M). Best safe profit: Prison -3 (3.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 6.03M | 3.03M | 447k | 2.58M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (36%) | 6.00M | 3.65M | 451k | 3.20M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.86M | 2.79M | 429k | 2.36M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 5.42M | 2.68M | 568k | 2.12M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (28%) | 5.39M | 2.68M | 423k | 2.25M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (212%) | 7.36M | 4.67M | 3.09M | 1.58M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (162%) | 6.15M | 3.76M | 1.66M | 2.10M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (248%) | 5.66M | 4.50M | 4.06M | 446k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 570k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (212%) | 4.48M | 2.46M | 3.78M | -1.32M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -503k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (223%) | 4.08M | 2.76M | 3.18M | -420k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -230k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (167%) | 3.94M | 2.30M | 1.39M | 904k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (100%) | 3.48M | 561k | 1.00M | -439k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -239k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (178%) | 2.64M | 1.34M | 3.03M | -1.69M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -615k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (192%) | 2.22M | 1.40M | 1.81M | -405k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (235%) | 1.76M | 938k | 2.23M | -1.30M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Nimmersatt's Dragons (6.31M). Best safe profit: Prison -3 (3.24M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 6.31M | 3.17M | 440k | 2.73M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (33%) | 6.05M | 3.68M | 443k | 3.24M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.92M | 2.82M | 423k | 2.40M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (27%) | 5.61M | 2.78M | 423k | 2.36M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 5.55M | 2.75M | 560k | 2.19M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (200%) | 7.51M | 4.77M | 3.06M | 1.71M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (153%) | 6.28M | 3.84M | 1.62M | 2.22M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (234%) | 5.77M | 4.59M | 4.01M | 581k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 680k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (200%) | 4.56M | 2.51M | 3.74M | -1.23M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -434k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (210%) | 4.16M | 2.81M | 3.14M | -324k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -144k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (157%) | 4.00M | 2.33M | 1.35M | 979k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (94%) | 3.54M | 571k | 955k | -384k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -226k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (168%) | 2.70M | 1.37M | 3.00M | -1.63M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -568k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (181%) | 2.26M | 1.43M | 1.77M | -339k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (221%) | 1.79M | 952k | 2.18M | -1.23M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Nimmersatt's Dragons (6.63M). Best safe profit: Prison -3 (3.41M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 6.63M | 3.33M | 450k | 2.88M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 6.63M | 3.16M | 501k | 2.66M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 6.36M | 3.87M | 463k | 3.41M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 5.94M | 2.00M | 559k | 1.44M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (25%) | 5.89M | 2.92M | 436k | 2.49M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (188%) | 7.73M | 4.91M | 3.08M | 1.83M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (144%) | 6.46M | 3.95M | 1.62M | 2.33M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (221%) | 5.94M | 4.72M | 4.02M | 705k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 781k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (188%) | 4.67M | 2.57M | 3.72M | -1.15M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -374k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (198%) | 4.27M | 2.88M | 3.13M | -241k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -67k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (148%) | 4.13M | 2.41M | 1.35M | 1.06M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (89%) | 3.63M | 585k | 929k | -344k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -215k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (158%) | 2.76M | 1.40M | 2.96M | -1.56M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -522k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (170%) | 2.31M | 1.46M | 1.74M | -283k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (209%) | 1.82M | 972k | 2.16M | -1.19M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Cobra Bastion (6.86M). Best safe profit: Prison -3 (3.46M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 6.86M | 3.27M | 485k | 2.79M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 6.73M | 3.38M | 443k | 2.94M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | 6.43M | 3.92M | 455k | 3.46M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (37%) | 5.97M | 2.01M | 550k | 1.46M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (77%) | 7.28M | 2.91M | 685k | 2.22M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (178%) | 7.86M | 4.99M | 3.03M | 1.96M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (136%) | 6.58M | 4.02M | 1.58M | 2.45M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (209%) | 6.05M | 4.81M | 3.97M | 841k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 892k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (150%) | 5.87M | 3.42M | 2.08M | 1.34M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (178%) | 4.76M | 2.62M | 3.68M | -1.06M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -314k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (188%) | 4.34M | 2.94M | 3.08M | -146k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 18k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (84%) | 3.69M | 595k | 885k | -290k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -203k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (150%) | 2.81M | 1.42M | 2.91M | -1.49M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -468k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (161%) | 2.35M | 1.48M | 1.70M | -216k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (198%) | 1.86M | 992k | 2.13M | -1.14M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Cobra Bastion (6.89M). Best safe profit: Prison -3 (3.54M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (36%) | 6.89M | 3.28M | 479k | 2.80M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 6.85M | 3.44M | 437k | 3.00M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (27%) | 6.54M | 3.98M | 442k | 3.54M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 6.10M | 2.06M | 542k | 1.51M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 7.47M | 2.98M | 651k | 2.33M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (79%) | 3.76M | 606k | 843k | -237k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -190k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (169%) | 7.99M | 5.07M | 2.99M | 2.08M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (129%) | 6.71M | 4.10M | 1.54M | 2.56M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (198%) | 6.14M | 4.88M | 3.91M | 976k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 1.02M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (143%) | 6.00M | 3.50M | 2.05M | 1.44M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (169%) | 4.87M | 2.68M | 3.65M | -970k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -248k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (178%) | 4.41M | 2.98M | 3.03M | -48k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 106k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (142%) | 2.86M | 1.45M | 2.87M | -1.42M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -416k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (153%) | 2.40M | 1.51M | 1.67M | -154k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (188%) | 1.89M | 1.01M | 2.08M | -1.08M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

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
