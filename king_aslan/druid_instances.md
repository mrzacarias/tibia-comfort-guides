# King Aslan instanced hunts: druid (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo druid makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a druid and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical druid handles safely: 50: 362k (Cyclop Edron); 100: 1.25M (Ravenous Lava Lurker); 150: 1.89M (Hero Fortress); 200: 2.10M (Hero Fortress); 250: 2.30M (Hero Fortress); 300: 2.61M (Hero Fortress); 400: 3.29M (Were Lions); 500: 3.40M (Were Lions); 600: 4.75M (Summer Court); 800: 5.93M (Were Hyenas); 1000: 6.10M (Nimmersatt's Dragons).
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
- **Calibrated on real hunts:** the guide splits each kill into fighting and walking + looting. On five tested Hero hunts (levels about 223 to 340), the real fights were 1.6 times faster than the model's near level 220 and 2.05 times faster from 300 (a straight line between, flat outside: gear, Wheel and macros add damage the model doesn't track), and walking + looting takes 0.5 seconds a kill (area looting, a dense private instance; the model counts about 2.7). So instances with long fights (monsters with a lot of health) get a smaller boost than Hero's short ones. Hero hunts alone can't tell the two apart, so the 0.5 is the value that fits the five vocations' hunts best. Kills, XP, loot and supplies per hour follow, as far as the respawn allows; the five hunts land within 11% of the guide. Supplies per kill are cut to 82%.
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

Best safe XP: Cyclop Edron (362k). Best safe profit: Cyclop Edron (12k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (39%) | 362k | 110k | 99k | 12k | 2.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (53%) | 706k | 507k | 100k | 408k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (43%) | 138k | 0 | 38k | -38k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (653%) | 1.49M | 919k | 588k | 331k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (92%) | 899k | 474k | 236k | 237k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (150%) | 758k | 388k | 127k | 261k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (219%) | 472k | 249k | 344k | -94k | 1.1 | Gazer Spectre 100% |

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.25M). Best safe profit: Stonerefiner (467k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (40%) | 1.25M | 0 | 276k | -276k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -3k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (26%) | 792k | 569k | 114k | 455k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (23%) | 511k | 156k | 79k | 77k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 4: 103k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (56%) | 1.56M | 823k | 214k | 609k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (337%) | 2.26M | 1.40M | 373k | 1.02M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (94%) | 1.02M | 523k | 118k | 405k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (105%) | 964k | 510k | 326k | 183k | 1.1 | Gazer Spectre 100% |

## Levels 150–200

Best safe XP: Hero Fortress (1.89M). Best safe profit: Hero Fortress (802k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (40%) | 1.89M | 997k | 195k | 802k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (28%) | 1.50M | 0 | 256k | -256k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (39%) | 1.23M | 600k | 201k | 400k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (18%) | 1.09M | 781k | 89k | 692k | 3.3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (70%) | 1.15M | 608k | 294k | 314k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (66%) | 1.06M | 545k | 109k | 436k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (98%) | 2.02M | 1.51M | 282k | 1.23M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (187%) | 1.99M | 1.07M | 387k | 685k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (253%) | 521k | 157k | 660k | -503k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 200–250

Best safe XP: Hero Fortress (2.10M). Best safe profit: Hero Fortress (927k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (31%) | 2.10M | 1.11M | 181k | 927k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (27%) | 1.23M | 601k | 154k | 447k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (13%) | 1.06M | 762k | 91k | 671k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (12%) | 644k | 196k | 49k | 148k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (75%) | 2.27M | 1.70M | 258k | 1.44M | 3.1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (54%) | 1.28M | 675k | 276k | 399k | 1.1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (49%) | 1.13M | 579k | 100k | 479k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (131%) | 2.28M | 1.23M | 358k | 873k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (194%) | 613k | 185k | 566k | -381k | 2.7 | Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 250–300

Best safe XP: Hero Fortress (2.30M). Best safe profit: Iksupan (1.49M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (25%) | 2.30M | 1.21M | 190k | 1.02M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (36%) | 2.20M | 1.71M | 226k | 1.49M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | 1.36M | 663k | 157k | 505k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (40%) | 1.22M | 627k | 101k | 526k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (72%) | 2.54M | 1.26M | 348k | 914k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (62%) | 2.47M | 1.85M | 269k | 1.58M | 3.1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (62%) | 1.61M | 543k | 320k | 222k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (44%) | 1.40M | 742k | 294k | 448k | 1.1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (65%) | 1.26M | 603k | 325k | 278k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (65%) | 793k | 474k | 391k | 82k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (305%) | 4.22M | 1.68M | 1.12M | 567k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (156%) | 3.15M | 1.59M | 537k | 1.06M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (104%) | 3.04M | 1.85M | 365k | 1.48M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (115%) | 2.61M | 1.29M | 469k | 826k | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (117%) | 2.61M | 1.09M | 278k | 808k | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (150%) | 1.49M | 669k | 326k | 343k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (165%) | 1.31M | 836k | 301k | 535k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (126%) | 1.19M | 774k | 261k | 513k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (110%) | 1.05M | 486k | 277k | 209k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Best safe XP: Hero Fortress (2.61M). Best safe profit: Iksupan (1.77M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (21%) | 2.61M | 1.37M | 204k | 1.17M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (30%) | 2.59M | 2.02M | 245k | 1.77M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (37%) | 1.79M | 948k | 341k | 607k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (18%) | 1.53M | 744k | 167k | 576k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (34%) | 1.36M | 696k | 106k | 590k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (61%) | 2.94M | 1.46M | 387k | 1.07M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (52%) | 2.84M | 2.13M | 298k | 1.83M | 3.1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (65%) | 2.39M | 1.15M | 471k | 677k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (52%) | 1.90M | 640k | 363k | 277k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (55%) | 944k | 564k | 441k | 123k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (256%) | 4.90M | 1.96M | 1.21M | 753k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (130%) | 3.61M | 1.83M | 563k | 1.26M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (87%) | 3.56M | 2.17M | 406k | 1.76M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (95%) | 3.11M | 1.54M | 524k | 1.01M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (99%) | 3.00M | 1.25M | 310k | 939k | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (125%) | 1.78M | 798k | 369k | 429k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (139%) | 1.54M | 982k | 337k | 644k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (106%) | 1.41M | 914k | 292k | 622k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (91%) | 1.27M | 584k | 315k | 269k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Best safe XP: Iksupan (2.64M). Best safe profit: Iksupan (1.82M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (26%) | 2.64M | 2.06M | 240k | 1.82M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (18%) | 2.61M | 1.37M | 203k | 1.17M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (32%) | 1.80M | 953k | 334k | 619k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.55M | 754k | 168k | 586k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (62%) | 3.69M | 1.83M | 403k | 1.43M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (73%) | 3.65M | 2.22M | 395k | 1.83M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (73%) | 3.09M | 1.67M | 409k | 1.26M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (45%) | 3.04M | 2.28M | 301k | 1.97M | 3.1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (55%) | 2.43M | 1.17M | 459k | 709k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (45%) | 1.96M | 662k | 357k | 306k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (48%) | 982k | 587k | 433k | 154k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (220%) | 5.06M | 2.02M | 1.17M | 846k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (111%) | 3.66M | 1.85M | 543k | 1.31M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (81%) | 3.21M | 1.59M | 512k | 1.08M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (86%) | 3.06M | 1.27M | 309k | 965k | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (106%) | 1.81M | 814k | 360k | 454k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (88%) | 1.72M | 792k | 362k | 430k | 2.4 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (120%) | 1.64M | 1.05M | 379k | 666k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 2: 698k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (92%) | 1.49M | 967k | 294k | 673k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Best safe XP: Were Lions (3.29M). Best safe profit: Were Lions (2.17M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (40%) | 3.29M | 2.46M | 293k | 2.17M | 3.1 | Werelion 51%, Werelioness 49% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 1.38M | 835k | 340k | 496k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (53%) | 3.84M | 1.91M | 395k | 1.51M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (63%) | 3.83M | 2.33M | 391k | 1.94M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (78%) | 3.82M | 1.59M | 316k | 1.28M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (72%) | 3.75M | 1.79M | 417k | 1.37M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (72%) | 3.51M | 1.76M | 379k | 1.38M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (70%) | 3.26M | 1.61M | 497k | 1.11M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (80%) | 2.01M | 1.16M | 389k | 770k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (49%) | 1.67M | 1.14M | 352k | 790k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (70%) | 1.59M | 886k | 360k | 526k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (68%) | 1.35M | 883k | 365k | 518k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (61%) | 177k | 107k | 470k | -363k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (112%) | 3.03M | 1.86M | 486k | 1.38M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (154%) | 2.59M | 1.57M | 448k | 1.12M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (150%) | 2.38M | 1.36M | 944k | 414k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: 445k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (124%) | 2.34M | 1.39M | 396k | 993k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Were Lions (3.29M). Best safe profit: Were Lions (2.18M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 1.41M | 854k | 334k | 520k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (72%) | 5.06M | 3.13M | 365k | 2.77M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (56%) | 3.94M | 2.40M | 382k | 2.01M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (70%) | 3.93M | 1.64M | 310k | 1.33M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (46%) | 3.85M | 1.91M | 383k | 1.53M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (63%) | 3.83M | 1.83M | 409k | 1.42M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (63%) | 3.63M | 1.82M | 372k | 1.45M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (62%) | 3.38M | 1.67M | 488k | 1.18M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (70%) | 2.07M | 1.19M | 382k | 811k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (44%) | 1.76M | 1.20M | 351k | 850k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (62%) | 1.62M | 902k | 352k | 550k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (60%) | 1.35M | 887k | 354k | 533k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (54%) | 177k | 107k | 463k | -357k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (99%) | 3.09M | 1.90M | 471k | 1.43M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (138%) | 2.69M | 1.62M | 440k | 1.18M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (133%) | 2.46M | 1.40M | 899k | 505k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (110%) | 2.38M | 1.41M | 386k | 1.03M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Were Lions (3.40M). Best safe profit: Were Lions (2.23M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 2.23M | 1.35M | 382k | 966k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 1.77M | 1.21M | 342k | 865k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (67%) | 5.13M | 3.18M | 354k | 2.82M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (66%) | 4.18M | 2.10M | 388k | 1.71M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (49%) | 4.04M | 2.46M | 373k | 2.09M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (63%) | 4.02M | 1.68M | 304k | 1.37M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (76%) | 4.02M | 2.03M | 506k | 1.53M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (56%) | 3.98M | 1.90M | 401k | 1.49M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (55%) | 3.50M | 1.73M | 478k | 1.25M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (62%) | 2.14M | 1.23M | 377k | 857k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (55%) | 1.68M | 939k | 349k | 590k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (53%) | 1.42M | 927k | 352k | 575k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (47%) | 177k | 107k | 457k | -350k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (89%) | 3.21M | 1.97M | 464k | 1.51M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (125%) | 2.76M | 1.67M | 431k | 1.24M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (119%) | 2.55M | 1.46M | 857k | 601k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (98%) | 2.43M | 1.44M | 376k | 1.06M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Summer Court (4.12M). Best safe profit: Were Lions (2.30M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (38%) | 4.12M | 2.05M | 370k | 1.68M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 2.32M | 1.40M | 379k | 1.02M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 1.87M | 1.27M | 342k | 932k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (60%) | 5.20M | 3.22M | 346k | 2.87M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (52%) | 4.73M | 2.88M | 388k | 2.49M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (60%) | 4.31M | 2.16M | 380k | 1.78M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (58%) | 4.13M | 1.72M | 300k | 1.42M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (68%) | 4.11M | 2.08M | 492k | 1.58M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 4.06M | 1.93M | 395k | 1.54M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (80%) | 3.27M | 2.01M | 451k | 1.56M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (56%) | 2.19M | 1.26M | 370k | 890k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 1.69M | 945k | 340k | 604k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (47%) | 1.44M | 942k | 344k | 598k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (42%) | 177k | 107k | 451k | -345k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (118%) | 3.14M | 1.80M | 1.05M | 750k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (114%) | 2.84M | 1.72M | 423k | 1.29M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (89%) | 2.48M | 1.47M | 369k | 1.10M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Summer Court (4.75M). Best safe profit: Were Lions (2.31M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 4.75M | 2.36M | 427k | 1.93M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 4.19M | 2.55M | 359k | 2.19M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (33%) | 2.35M | 1.42M | 373k | 1.05M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (34%) | 1.88M | 1.28M | 335k | 945k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (38%) | 177k | 107k | 447k | -340k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (55%) | 5.50M | 3.41M | 342k | 3.06M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 4.69M | 2.24M | 398k | 1.84M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (54%) | 4.38M | 2.20M | 374k | 1.83M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (62%) | 4.29M | 2.17M | 491k | 1.68M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (53%) | 4.13M | 1.72M | 295k | 1.42M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (73%) | 3.39M | 2.09M | 449k | 1.64M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (51%) | 2.22M | 1.28M | 365k | 915k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (45%) | 1.76M | 980k | 340k | 641k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (43%) | 1.47M | 966k | 342k | 624k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (108%) | 3.22M | 1.84M | 1.01M | 829k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (105%) | 2.90M | 1.75M | 417k | 1.34M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (81%) | 2.52M | 1.49M | 363k | 1.13M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Summer Court (4.75M). Best safe profit: Were Lions (2.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (35%) | 4.75M | 2.36M | 419k | 1.94M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (36%) | 4.29M | 2.61M | 354k | 2.25M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 2.84M | 1.94M | 415k | 1.53M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (31%) | 2.40M | 1.45M | 370k | 1.08M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 1.51M | 989k | 339k | 651k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 177k | 107k | 443k | -337k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 5.80M | 3.59M | 335k | 3.25M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 4.86M | 2.44M | 383k | 2.06M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (51%) | 4.78M | 2.28M | 391k | 1.89M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (57%) | 4.41M | 2.23M | 487k | 1.74M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (49%) | 4.20M | 1.75M | 292k | 1.46M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (67%) | 3.44M | 2.12M | 439k | 1.68M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (74%) | 2.56M | 1.52M | 357k | 1.16M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (47%) | 2.27M | 1.31M | 361k | 946k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (41%) | 1.79M | 1.00M | 336k | 664k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (99%) | 3.30M | 1.88M | 974k | 910k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (97%) | 2.98M | 1.80M | 413k | 1.39M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Prison -3 (5.10M). Best safe profit: Prison -3 (2.73M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 5.10M | 3.10M | 371k | 2.73M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (33%) | 4.88M | 2.42M | 409k | 2.01M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 4.72M | 2.92M | 266k | 2.65M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 4.35M | 2.07M | 380k | 1.69M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 4.05M | 2.03M | 341k | 1.69M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (31%) | 3.80M | 2.84M | 297k | 2.55M | 3.5 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (34%) | 2.94M | 2.01M | 410k | 1.60M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 2.64M | 1.59M | 360k | 1.23M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 1.80M | 1.01M | 330k | 677k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (36%) | 1.54M | 1.01M | 333k | 673k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (33%) | 177k | 107k | 438k | -332k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (52%) | 4.47M | 2.26M | 472k | 1.79M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (62%) | 3.49M | 2.15M | 427k | 1.72M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (69%) | 2.60M | 1.54M | 350k | 1.19M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (43%) | 2.31M | 1.33M | 355k | 976k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (91%) | 3.39M | 1.94M | 926k | 1.01M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (90%) | 3.03M | 1.83M | 403k | 1.43M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Were Hyenas (5.85M). Best safe profit: Were Hyenas (3.30M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | 5.85M | 3.62M | 317k | 3.30M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 5.46M | 3.33M | 430k | 2.89M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (31%) | 4.90M | 2.43M | 402k | 2.03M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 4.56M | 1.54M | 430k | 1.11M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 4.43M | 2.11M | 375k | 1.74M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 4.13M | 2.07M | 337k | 1.74M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (32%) | 2.97M | 2.02M | 405k | 1.62M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 2.76M | 1.67M | 346k | 1.32M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 2.36M | 1.36M | 352k | 1.01M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (34%) | 1.87M | 1.05M | 329k | 716k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (33%) | 1.54M | 1.01M | 327k | 682k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (30%) | 177k | 107k | 435k | -328k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (48%) | 4.47M | 2.26M | 461k | 1.80M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (57%) | 3.61M | 2.22M | 426k | 1.79M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (64%) | 2.62M | 1.56M | 344k | 1.21M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (85%) | 3.47M | 1.98M | 887k | 1.10M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (84%) | 3.11M | 1.88M | 400k | 1.48M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Were Hyenas (5.93M). Best safe profit: Were Hyenas (3.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | 5.93M | 3.67M | 310k | 3.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (37%) | 5.56M | 3.39M | 423k | 2.96M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.09M | 2.42M | 375k | 2.05M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (29%) | 4.99M | 2.48M | 397k | 2.08M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 4.80M | 2.38M | 510k | 1.87M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (207%) | 6.06M | 3.85M | 2.52M | 1.33M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (158%) | 5.01M | 3.06M | 1.33M | 1.73M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (242%) | 4.55M | 3.62M | 3.17M | 453k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 524k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (211%) | 3.55M | 1.95M | 3.01M | -1.06M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -400k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (222%) | 3.23M | 2.18M | 2.51M | -330k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -180k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (171%) | 3.13M | 1.83M | 1.15M | 677k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (180%) | 2.06M | 1.05M | 2.42M | -1.38M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -510k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (90%) | 1.76M | 284k | 471k | -187k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (194%) | 1.73M | 1.09M | 1.44M | -346k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (236%) | 1.37M | 728k | 1.75M | -1.02M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Were Hyenas (5.93M). Best safe profit: Were Hyenas (3.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (37%) | 5.93M | 3.67M | 305k | 3.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 5.62M | 3.42M | 416k | 3.01M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (39%) | 5.57M | 2.79M | 410k | 2.38M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (27%) | 5.24M | 2.60M | 400k | 2.20M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.14M | 2.45M | 370k | 2.08M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (195%) | 6.20M | 3.94M | 2.50M | 1.44M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (148%) | 5.12M | 3.13M | 1.30M | 1.83M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (228%) | 4.64M | 3.69M | 3.13M | 563k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 611k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (198%) | 3.62M | 1.99M | 2.98M | -983k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -346k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (208%) | 3.29M | 2.22M | 2.48M | -254k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -112k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (161%) | 3.18M | 1.86M | 1.12M | 737k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (170%) | 2.11M | 1.07M | 2.40M | -1.33M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -474k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (84%) | 1.79M | 289k | 467k | -177k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (182%) | 1.76M | 1.11M | 1.41M | -295k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (222%) | 1.38M | 738k | 1.71M | -974k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Nimmersatt's Dragons (5.88M). Best safe profit: Were Hyenas (3.28M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.88M | 2.95M | 406k | 2.54M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (35%) | 5.77M | 3.57M | 295k | 3.28M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (35%) | 5.70M | 3.47M | 419k | 3.05M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (26%) | 5.31M | 2.64M | 400k | 2.24M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 5.23M | 2.49M | 368k | 2.12M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (184%) | 6.27M | 3.98M | 2.47M | 1.51M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (140%) | 5.20M | 3.18M | 1.28M | 1.90M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (215%) | 4.73M | 3.76M | 3.11M | 656k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 692k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (162%) | 4.65M | 2.71M | 1.77M | 938k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (187%) | 3.68M | 2.03M | 2.94M | -915k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -298k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (197%) | 3.35M | 2.27M | 2.45M | -187k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -52k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (89%) | 2.84M | 458k | 735k | -277k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -168k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (160%) | 2.14M | 1.09M | 2.36M | -1.27M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -437k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (172%) | 1.80M | 1.13M | 1.38M | -250k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (210%) | 1.41M | 752k | 1.69M | -937k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Nimmersatt's Dragons (5.98M). Best safe profit: Were Hyenas (3.28M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (37%) | 5.98M | 3.00M | 400k | 2.60M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 5.89M | 2.81M | 418k | 2.39M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (33%) | 5.77M | 3.51M | 413k | 3.10M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (32%) | 5.77M | 3.57M | 290k | 3.28M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (79%) | 6.45M | 2.58M | 644k | 1.93M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (174%) | 6.39M | 4.06M | 2.44M | 1.62M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (132%) | 5.30M | 3.24M | 1.25M | 1.99M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (204%) | 4.82M | 3.84M | 3.07M | 765k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 793k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (154%) | 4.73M | 2.76M | 1.74M | 1.02M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (177%) | 3.76M | 2.07M | 2.91M | -844k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -251k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (186%) | 3.41M | 2.31M | 2.42M | -112k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 15k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (84%) | 2.89M | 466k | 701k | -235k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -159k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (151%) | 2.18M | 1.11M | 2.32M | -1.21M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -395k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (163%) | 1.83M | 1.15M | 1.35M | -198k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (198%) | 1.44M | 768k | 1.67M | -898k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Nimmersatt's Dragons (6.10M). Best safe profit: Were Hyenas (3.29M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 6.10M | 3.06M | 395k | 2.67M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.91M | 2.82M | 412k | 2.40M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (28%) | 5.89M | 3.58M | 402k | 3.18M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (30%) | 5.77M | 3.57M | 286k | 3.29M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (75%) | 6.65M | 2.65M | 616k | 2.04M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (80%) | 2.95M | 475k | 668k | -193k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -149k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (165%) | 6.50M | 4.12M | 2.40M | 1.72M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (125%) | 5.40M | 3.30M | 1.22M | 2.08M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (193%) | 4.90M | 3.90M | 3.02M | 873k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (146%) | 4.84M | 2.82M | 1.71M | 1.11M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (168%) | 3.84M | 2.12M | 2.89M | -776k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -200k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (177%) | 3.47M | 2.35M | 2.38M | -35k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 84k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (144%) | 2.23M | 1.13M | 2.29M | -1.16M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -355k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (154%) | 1.87M | 1.18M | 1.33M | -150k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (188%) | 1.46M | 779k | 1.63M | -852k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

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
