# King Aslan instanced hunts: druid (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo druid makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a druid and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical druid handles safely: 50: 256k (Cyclop Edron); 100: 1.62M (Ravenous Lava Lurker); 150: 1.81M (Hero Fortress); 200: 2.05M (Hero Fortress); 250: 2.24M (Asura Mirror); 300: 3.35M (Asura Mirror); 400: 3.99M (Asura Mirror); 500: 4.37M (Asura Mirror); 600: 4.94M (Summer Court); 800: 5.76M (Nimmersatt's Dragons); 1000: 6.58M (Cobra Bastion).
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
- **No imbuements in the numbers** (as the tested hunts), no Magic Shield.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.6 times slower than the tested druid (level ~220 to 227, magic level 83; the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 2.6 times the model's, as far as the respawn allows; supplies per kill are cut to 75%. The other tested hunt checks it (the model: 1,573 kills an hour, the hunt: 1,512).
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical druid: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 and no imbuements (as the tested hunts). Spell damage uses Canary's formulas (King Aslan runs on Canary); Forked Glacier, too new for Canary, uses its TibiaWiki base power the same way; Strong Ice Wave's strength with the Wheel upgrade is fitted on the two tested hunts. Area spells hit the whole pull; Forked Glacier chains to 7 monsters.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura vita`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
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
- **Hero Fortress again**, the same druid right after, level ~220 to 227, 10.8 minutes, with Strong Ice Wave (and its Wheel upgrade) in Forked Thorns' place: 320 kills (Hero 134, Vicious Squire 109, Renegade Knight 47, Vile Grandmaster 27, Lich 3) = 1,770 an hour, **1.98M raw XP an hour**, 174k supplies (98 a kill) and 432k healing an hour; loot about 614k an hour at NPC prices. The model before calibration, at 222: 694 kills an hour and 131 gold of supplies a kill. This hunt sets the pace and the supplies; the first one checks them.
- For comparison, in the same instance: a level 214 to 225 sorcerer about 1.9M raw XP an hour with 82k supplies, a level 235 knight 1.70M (1.96M with Blood Rage) (the other guides).

## Levels 50–100

Best safe XP: Cyclop Edron (256k). Best safe profit: Cyclop Edron (33k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (37%) | 256k | 78k | 45k | 33k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (55%) | 546k | 280k | 80k | 200k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (45%) | 538k | 387k | 65k | 321k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (41%) | 214k | 0 | 46k | -46k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (639%) | 1.85M | 1.15M | 650k | 498k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (85%) | 1.04M | 547k | 237k | 310k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (213%) | 700k | 370k | 457k | -87k | 1.1 | Gazer Spectre 100% |

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.62M). Best safe profit: Stonerefiner (372k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (38%) | 1.62M | 0 | 321k | -321k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (35%) | 652k | 334k | 68k | 267k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (23%) | 613k | 440k | 79k | 361k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (20%) | 299k | 91k | 41k | 50k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (52%) | 1.57M | 828k | 192k | 635k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (331%) | 2.63M | 1.63M | 392k | 1.24M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (103%) | 1.35M | 715k | 413k | 302k | 1.1 | Gazer Spectre 100% |

## Levels 150–200

Best safe XP: Hero Fortress (1.81M). Best safe profit: Hero Fortress (788k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (37%) | 1.81M | 956k | 167k | 788k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (39%) | 1.16M | 565k | 172k | 394k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (17%) | 762k | 548k | 56k | 491k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (25%) | 725k | 371k | 67k | 304k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (27%) | 653k | 0 | 98k | -98k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (69%) | 1.61M | 849k | 371k | 477k | 1.1 | Gazer Spectre 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (182%) | 2.60M | 1.40M | 457k | 948k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (95%) | 2.28M | 1.70M | 285k | 1.42M | 3.1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (258%) | 805k | 243k | 933k | -690k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 200–250

Best safe XP: Hero Fortress (2.05M). Best safe profit: Hero Fortress (922k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (28%) | 2.05M | 1.08M | 158k | 922k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (27%) | 1.24M | 606k | 140k | 466k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | 835k | 600k | 65k | 535k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (19%) | 821k | 421k | 66k | 355k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (11%) | 402k | 123k | 27k | 96k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (74%) | 2.61M | 1.95M | 266k | 1.69M | 3.1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (53%) | 1.80M | 949k | 352k | 598k | 1.1 | Gazer Spectre 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (126%) | 2.98M | 1.61M | 420k | 1.19M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (190%) | 945k | 285k | 763k | -478k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

## Levels 250–300

Best safe XP: Asura Mirror (2.24M). Best safe profit: Iksupan (1.39M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 2.24M | 947k | 264k | 683k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (23%) | 2.07M | 1.09M | 153k | 937k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | 2.02M | 1.57M | 186k | 1.38M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | 1.27M | 618k | 133k | 485k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | 835k | 600k | 64k | 535k | 3.3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (71%) | 3.13M | 1.56M | 386k | 1.17M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (60%) | 2.61M | 1.95M | 255k | 1.70M | 3.1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (54%) | 2.44M | 1.58M | 368k | 1.22M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (61%) | 2.16M | 728k | 390k | 338k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (43%) | 1.80M | 949k | 341k | 608k | 1.1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 1.68M | 808k | 399k | 409k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (64%) | 1.57M | 1.00M | 326k | 678k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (64%) | 1.06M | 634k | 472k | 162k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (300%) | 5.18M | 2.07M | 1.22M | 852k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (102%) | 3.73M | 2.27M | 403k | 1.87M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (155%) | 3.66M | 1.85M | 552k | 1.30M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (111%) | 3.33M | 1.65M | 535k | 1.11M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (145%) | 1.98M | 890k | 391k | 499k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (106%) | 1.40M | 644k | 331k | 313k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Best safe XP: Asura Mirror (3.35M). Best safe profit: Iksupan (1.45M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.35M | 1.41M | 282k | 1.13M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | 2.10M | 1.11M | 147k | 961k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (29%) | 2.09M | 1.63M | 178k | 1.45M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (37%) | 1.97M | 1.04M | 340k | 704k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (18%) | 1.32M | 642k | 131k | 511k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (13%) | 840k | 430k | 59k | 371k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (70%) | 3.72M | 1.85M | 385k | 1.46M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (66%) | 2.67M | 1.28M | 481k | 798k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (51%) | 2.64M | 1.98M | 249k | 1.73M | 3.1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (46%) | 2.55M | 1.66M | 357k | 1.30M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (52%) | 2.20M | 743k | 382k | 361k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (54%) | 1.60M | 1.02M | 316k | 705k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (54%) | 1.09M | 653k | 460k | 193k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (252%) | 5.28M | 2.11M | 1.15M | 960k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (84%) | 3.82M | 2.32M | 391k | 1.93M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (130%) | 3.67M | 1.86M | 519k | 1.34M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (92%) | 3.44M | 1.70M | 521k | 1.18M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (121%) | 2.05M | 919k | 383k | 536k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (88%) | 1.46M | 671k | 327k | 344k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Best safe XP: Asura Mirror (3.50M). Best safe profit: Iksupan (1.60M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (35%) | 3.50M | 1.48M | 288k | 1.19M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (39%) | 2.70M | 1.75M | 363k | 1.39M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (25%) | 2.28M | 1.78M | 187k | 1.59M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (17%) | 2.24M | 1.18M | 157k | 1.03M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Safe (32%) | 2.03M | 1.07M | 340k | 733k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.41M | 687k | 139k | 548k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (71%) | 4.01M | 2.44M | 390k | 2.05M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | 3.99M | 1.98M | 391k | 1.59M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (78%) | 3.62M | 1.79M | 519k | 1.27M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (70%) | 3.32M | 1.79M | 395k | 1.39M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (44%) | 2.90M | 2.17M | 257k | 1.91M | 3.1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (55%) | 2.77M | 1.33M | 478k | 850k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (45%) | 2.31M | 779k | 381k | 398k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (47%) | 1.75M | 1.12M | 365k | 750k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 2: 781k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (75%) | 1.52M | 702k | 325k | 377k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (47%) | 1.15M | 687k | 457k | 230k | 2.4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (216%) | 5.52M | 2.20M | 1.13M | 1.07M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (111%) | 3.85M | 1.95M | 518k | 1.43M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (103%) | 2.12M | 950k | 379k | 571k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 400–450

Best safe XP: Asura Mirror (3.99M). Best safe profit: Were Lions (2.06M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 3.99M | 1.69M | 273k | 1.41M | 3.5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 1.67M | 1.01M | 370k | 639k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (71%) | 4.26M | 2.03M | 431k | 1.60M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (62%) | 4.18M | 2.54M | 383k | 2.16M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (51%) | 4.12M | 2.05M | 381k | 1.67M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (69%) | 3.91M | 1.96M | 378k | 1.58M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | 3.67M | 1.82M | 503k | 1.31M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 3.36M | 1.81M | 382k | 1.43M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (65%) | 3.01M | 1.82M | 466k | 1.35M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (78%) | 2.43M | 1.40M | 424k | 975k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (49%) | 1.96M | 1.34M | 372k | 966k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (70%) | 1.87M | 1.05M | 384k | 661k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (66%) | 1.60M | 1.05M | 392k | 655k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (60%) | 220k | 132k | 527k | -395k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (110%) | 3.38M | 2.08M | 489k | 1.59M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (145%) | 2.81M | 1.61M | 969k | 638k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (122%) | 2.73M | 1.62M | 419k | 1.20M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Asura Mirror (4.31M). Best safe profit: Were Lions (2.06M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 4.31M | 1.82M | 275k | 1.54M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 1.71M | 1.03M | 365k | 667k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (72%) | 4.56M | 2.82M | 299k | 2.52M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (62%) | 4.35M | 2.07M | 421k | 1.65M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (54%) | 4.27M | 2.60M | 373k | 2.23M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (45%) | 4.14M | 2.05M | 370k | 1.68M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (60%) | 4.03M | 2.02M | 370k | 1.65M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (59%) | 3.79M | 1.88M | 492k | 1.39M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (57%) | 3.11M | 1.88M | 457k | 1.42M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (69%) | 2.50M | 1.44M | 416k | 1.02M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (44%) | 2.06M | 1.40M | 370k | 1.03M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (61%) | 1.91M | 1.06M | 376k | 688k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (58%) | 1.61M | 1.05M | 381k | 671k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (52%) | 220k | 132k | 520k | -388k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (97%) | 3.44M | 2.12M | 472k | 1.64M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (128%) | 2.90M | 1.66M | 919k | 740k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (108%) | 2.78M | 1.65M | 407k | 1.24M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Asura Mirror (4.37M). Best safe profit: Were Lions (2.09M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (34%) | 4.37M | 1.85M | 269k | 1.58M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.65M | 1.60M | 408k | 1.19M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 2.07M | 1.41M | 361k | 1.05M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (67%) | 4.61M | 2.85M | 288k | 2.56M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (63%) | 4.56M | 2.29M | 379k | 1.91M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 4.49M | 2.14M | 412k | 1.73M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (48%) | 4.37M | 2.66M | 364k | 2.30M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (76%) | 4.17M | 2.11M | 476k | 1.63M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (52%) | 3.92M | 1.94M | 481k | 1.46M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (50%) | 3.19M | 1.93M | 447k | 1.48M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (61%) | 2.58M | 1.49M | 410k | 1.08M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (54%) | 1.98M | 1.10M | 372k | 733k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (51%) | 1.67M | 1.10M | 378k | 719k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (46%) | 220k | 132k | 513k | -381k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (87%) | 3.56M | 2.19M | 464k | 1.73M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (115%) | 3.01M | 1.72M | 872k | 847k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (97%) | 2.83M | 1.68M | 397k | 1.28M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Asura Mirror (4.44M). Best safe profit: Were Lions (2.15M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (31%) | 4.44M | 1.88M | 265k | 1.61M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.38M | 2.18M | 354k | 1.82M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 2.74M | 1.66M | 404k | 1.25M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 2.17M | 1.48M | 359k | 1.12M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (50%) | 5.00M | 3.05M | 369k | 2.68M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (57%) | 4.68M | 2.35M | 370k | 1.98M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (60%) | 4.65M | 2.88M | 281k | 2.60M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 4.58M | 2.18M | 405k | 1.78M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (68%) | 4.24M | 2.15M | 461k | 1.68M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (78%) | 3.62M | 2.23M | 449k | 1.78M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (45%) | 3.27M | 1.98M | 438k | 1.54M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (55%) | 2.63M | 1.52M | 403k | 1.11M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 1.99M | 1.11M | 363k | 748k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (46%) | 1.70M | 1.11M | 370k | 745k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (41%) | 220k | 132k | 507k | -374k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (114%) | 3.66M | 2.09M | 1.06M | 1.04M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (87%) | 2.89M | 1.71M | 388k | 1.32M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Summer Court (4.94M). Best safe profit: Prison -3 (2.40M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.94M | 2.45M | 400k | 2.05M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 4.51M | 2.75M | 348k | 2.40M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (28%) | 4.50M | 1.90M | 260k | 1.64M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.15M | 2.15M | 428k | 1.72M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (39%) | 3.04M | 1.84M | 414k | 1.42M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 2.78M | 1.68M | 398k | 1.28M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | 220k | 132k | 502k | -370k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 5.21M | 2.48M | 402k | 2.08M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (55%) | 4.84M | 2.99M | 274k | 2.72M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 4.76M | 2.39M | 364k | 2.02M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (62%) | 4.40M | 2.23M | 457k | 1.77M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (71%) | 3.74M | 2.30M | 446k | 1.86M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (54%) | 3.21M | 1.79M | 461k | 1.33M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (80%) | 2.92M | 1.73M | 382k | 1.35M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (50%) | 2.67M | 1.54M | 397k | 1.14M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (41%) | 1.74M | 1.14M | 366k | 774k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (104%) | 3.74M | 2.14M | 1.01M | 1.12M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Summer Court (4.94M). Best safe profit: Prison -3 (2.46M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (34%) | 4.94M | 2.45M | 392k | 2.06M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (35%) | 4.60M | 2.80M | 343k | 2.46M | 3.3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (26%) | 4.58M | 1.93M | 254k | 1.68M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 4.33M | 2.17M | 342k | 1.83M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (37%) | 3.42M | 2.07M | 426k | 1.64M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.20M | 2.19M | 422k | 1.76M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 3.01M | 1.82M | 386k | 1.43M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 2.10M | 1.17M | 357k | 816k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 1.78M | 1.17M | 363k | 804k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 220k | 132k | 498k | -365k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | 5.30M | 2.52M | 394k | 2.13M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 5.02M | 3.11M | 264k | 2.84M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (57%) | 4.50M | 2.27M | 450k | 1.82M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (66%) | 3.79M | 2.33M | 436k | 1.89M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (73%) | 2.97M | 1.76M | 375k | 1.38M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (45%) | 2.73M | 1.57M | 393k | 1.18M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (96%) | 3.83M | 2.19M | 976k | 1.21M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Prison -3 (5.33M). Best safe profit: Prison -3 (2.89M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 5.33M | 3.24M | 350k | 2.89M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (32%) | 5.05M | 2.51M | 382k | 2.13M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 4.87M | 2.32M | 387k | 1.94M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (24%) | 4.69M | 1.98M | 247k | 1.73M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (36%) | 4.43M | 2.23M | 336k | 1.89M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 4.33M | 2.68M | 221k | 2.46M | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (34%) | 3.48M | 2.10M | 416k | 1.69M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 3.30M | 2.25M | 416k | 1.84M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 3.18M | 1.92M | 369k | 1.55M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 2.11M | 1.18M | 350k | 829k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 1.81M | 1.19M | 356k | 829k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (32%) | 220k | 132k | 492k | -360k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (52%) | 4.55M | 2.30M | 436k | 1.86M | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (60%) | 3.84M | 2.36M | 423k | 1.94M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (67%) | 3.01M | 1.78M | 367k | 1.42M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (42%) | 2.78M | 1.60M | 386k | 1.21M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (88%) | 3.93M | 2.25M | 923k | 1.32M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Prison -3 (5.64M). Best safe profit: Prison -3 (3.03M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 5.64M | 3.44M | 402k | 3.03M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.10M | 2.52M | 503k | 2.02M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (30%) | 5.07M | 2.52M | 375k | 2.14M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | 5.05M | 3.13M | 249k | 2.88M | 5.5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.02M | 2.52M | 345k | 2.17M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 4.99M | 1.68M | 427k | 1.26M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 4.96M | 2.36M | 381k | 1.98M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 4.11M | 2.81M | 429k | 2.38M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (31%) | 3.55M | 2.15M | 411k | 1.74M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 3.24M | 1.96M | 366k | 1.59M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 2.83M | 1.63M | 382k | 1.25M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (34%) | 2.19M | 1.22M | 348k | 873k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (32%) | 1.82M | 1.19M | 350k | 839k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (30%) | 220k | 132k | 488k | -356k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (56%) | 3.95M | 2.43M | 420k | 2.01M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | 3.04M | 1.80M | 361k | 1.44M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (82%) | 4.02M | 2.29M | 880k | 1.41M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Nimmersatt's Dragons (5.76M). Best safe profit: Prison -3 (3.09M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.76M | 2.89M | 391k | 2.50M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (36%) | 5.73M | 3.49M | 394k | 3.09M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.60M | 2.67M | 375k | 2.29M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 5.18M | 2.56M | 496k | 2.07M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (28%) | 5.15M | 2.56M | 369k | 2.19M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (212%) | 7.03M | 4.46M | 2.70M | 1.76M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (162%) | 5.88M | 3.59M | 1.45M | 2.14M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (248%) | 5.41M | 4.30M | 3.54M | 757k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 792k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (212%) | 4.27M | 2.35M | 3.31M | -952k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -315k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (223%) | 3.90M | 2.64M | 2.78M | -142k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -5k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (167%) | 3.76M | 2.19M | 1.22M | 977k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (100%) | 3.32M | 536k | 874k | -338k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -179k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (178%) | 2.52M | 1.28M | 2.64M | -1.36M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -475k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (192%) | 2.12M | 1.34M | 1.58M | -239k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (235%) | 1.68M | 896k | 1.95M | -1.06M | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Nimmersatt's Dragons (6.02M). Best safe profit: Prison -3 (3.13M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 6.02M | 3.02M | 384k | 2.64M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (33%) | 5.78M | 3.52M | 387k | 3.13M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.65M | 2.69M | 370k | 2.32M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (27%) | 5.36M | 2.66M | 369k | 2.29M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 5.30M | 2.62M | 489k | 2.13M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (200%) | 7.17M | 4.55M | 2.67M | 1.88M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (153%) | 6.00M | 3.67M | 1.42M | 2.25M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (234%) | 5.51M | 4.38M | 3.50M | 882k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 908k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (200%) | 4.36M | 2.40M | 3.26M | -866k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -253k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (210%) | 3.97M | 2.69M | 2.74M | -54k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 74k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (157%) | 3.82M | 2.22M | 1.18M | 1.04M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (94%) | 3.38M | 546k | 834k | -289k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -167k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (168%) | 2.58M | 1.31M | 2.62M | -1.31M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -432k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (181%) | 2.16M | 1.36M | 1.54M | -180k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (221%) | 1.71M | 909k | 1.91M | -999k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Nimmersatt's Dragons (6.34M). Best safe profit: Prison -3 (3.30M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 6.34M | 3.18M | 393k | 2.79M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 6.33M | 3.02M | 438k | 2.58M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 6.08M | 3.70M | 404k | 3.30M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 5.67M | 1.91M | 489k | 1.42M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (25%) | 5.62M | 2.79M | 381k | 2.41M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (188%) | 7.38M | 4.69M | 2.69M | 2.00M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (144%) | 6.17M | 3.77M | 1.41M | 2.36M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (221%) | 5.67M | 4.51M | 3.51M | 1.00M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (188%) | 4.46M | 2.46M | 3.25M | -793k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -198k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (198%) | 4.07M | 2.75M | 2.73M | 24k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 146k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (148%) | 3.94M | 2.30M | 1.18M | 1.12M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (89%) | 3.46M | 559k | 812k | -253k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -157k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (158%) | 2.63M | 1.34M | 2.58M | -1.25M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -391k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (170%) | 2.21M | 1.39M | 1.52M | -128k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (209%) | 1.74M | 928k | 1.89M | -958k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Cobra Bastion (6.55M). Best safe profit: Prison -3 (3.35M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 6.55M | 3.12M | 424k | 2.70M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 6.43M | 3.23M | 387k | 2.84M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | 6.15M | 3.74M | 397k | 3.34M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (37%) | 5.70M | 1.92M | 480k | 1.44M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (77%) | 6.95M | 2.78M | 599k | 2.18M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (178%) | 7.51M | 4.77M | 2.65M | 2.12M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (136%) | 6.28M | 3.84M | 1.38M | 2.47M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (209%) | 5.78M | 4.60M | 3.47M | 1.13M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (150%) | 5.60M | 3.27M | 1.82M | 1.45M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (178%) | 4.55M | 2.50M | 3.21M | -709k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -143k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (188%) | 4.15M | 2.80M | 2.69M | 112k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 224k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (84%) | 3.52M | 568k | 773k | -205k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -146k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (150%) | 2.68M | 1.36M | 2.54M | -1.18M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -343k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (161%) | 2.25M | 1.42M | 1.48M | -68k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (198%) | 1.78M | 947k | 1.86M | -912k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Cobra Bastion (6.58M). Best safe profit: Prison -3 (3.42M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (36%) | 6.58M | 3.13M | 418k | 2.72M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 6.54M | 3.28M | 381k | 2.90M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (27%) | 6.25M | 3.80M | 386k | 3.42M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 5.82M | 1.96M | 474k | 1.49M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 7.13M | 2.85M | 569k | 2.28M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (79%) | 3.59M | 579k | 737k | -158k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -135k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (169%) | 7.63M | 4.84M | 2.61M | 2.23M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (129%) | 6.41M | 3.92M | 1.34M | 2.57M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (198%) | 5.86M | 4.66M | 3.41M | 1.25M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (143%) | 5.73M | 3.34M | 1.79M | 1.55M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (169%) | 4.65M | 2.56M | 3.19M | -629k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -83k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (178%) | 4.22M | 2.85M | 2.65M | 201k | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 305k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (142%) | 2.74M | 1.39M | 2.51M | -1.12M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -296k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (153%) | 2.29M | 1.45M | 1.46M | -11k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (188%) | 1.80M | 961k | 1.82M | -859k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |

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
