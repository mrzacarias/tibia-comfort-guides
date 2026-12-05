# King Aslan instanced hunts: paladin (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo paladin makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a paladin and calibrated on three tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical paladin handles safely: 50: 191k (Cyclop Edron); 100: 588k (Stonerefiner); 150: 1.69M (Hero Fortress); 200: 2.16M (Ravenous Lava Lurker); 250: 1.99M (Iksupan); 300: 3.23M (Asura Mirror); 400: 4.00M (Asura Mirror); 500: 4.40M (Asura Mirror); 600: 5.25M (Winter Court); 800: 7.05M (Winter Court); 1000: 7.94M (Winter Court).
- **Danger:** a paladin has about two-thirds of a knight's health. Instances that hit too hard are marked **Hard** (the worst round takes 40% to 80% of your health) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested paladin hunted the Hero instance at about levels 201 to 218, where it shows as Safe (about 30%).
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Divine Barrage (`exori dir san`, from level 70) > Ethereal Barrage (`exori dir moe`, from 60).
  - Six or more: Divine Grenade (`exevo tempo mas san`) first, **from level 300 only**. King Aslan's spell list shows it at level 1, but the spell also needs a Wheel of Destiny Revelation stage (250 points in one quadrant, about level 300); without it, it doesn't cast. The tested paladin never cast it at levels 201 to 211.
  - One monster: Ethereal Spear (`exori con`).
  - Stance: Sharpshooter (`utori con`) on: 32% more distance fighting.
  - Healing: `exura` at 90% health, `exura gran` at 80%, `exura gran san` at 50%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. In the tested hunts this ladder used 37% fewer potions per kill than `exura san` at 90% and `exura gran san` at 70%, for the same healing: `exura` heals the most per mana.
  - Divine Barrage costs supplies: without it the Hero instance at 214 gives 4% (diamond arrows) to 8% (burst arrows) less raw XP for about the same profit. It stays in the macro because it helps in other hunts.
- **Arrows:** one shot every 2 seconds, all hunt (1,800 an hour).
  - Below level 150: burst arrows. They're conjured (`exevo con flam`), so they cost no gold here. The Hunt Analyser still prices them (about 36k an hour), so its supplies show more than this guide.
  - From level 150: diamond arrows, 130 gold each at NPCs: 234k an hour in Supplies/h. They hit harder and hit 21 squares around the target instead of 9, so kills come faster and you take less damage per kill. In the Hero instance at 214 they give **about 19% more raw XP** (1.84M against 1.55M an hour) for **about 60k less profit an hour** (244k against 306k, at the tested hunts' loot, below the tables' 2×). The tested diamond hunt made 1,659 kills an hour (burst: 1,385) and about the same profit at NPC prices as the burst hunt with free arrows (about 300k an hour), with luckier loot.
- **No imbuements in the numbers** (as the tested hunts): a Void imbuement's mana leech lowers the supplies.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.6 times slower than a tested paladin (three Hero hunts, about levels 201 to 218, distance 90, magic level 23; the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 2.6 times the model's, as far as the respawn allows. The model also spent more potions per kill than the hunts with the healing above: 250 gold against 139 with burst arrows, 174 against 72 with diamond arrows. So potions are cut to 56% below level 150 and to 41% from 150.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical paladin: distance fighting on the public guides' skill path (97 at 200, 107 at 600, 115 at 1000), magic level 30 at 200, then about one level per 50 (35 at 400, 45 at 1000), the public estimates' paladin gear, the Wheel of Destiny's health, a rift bow with burst arrows (diamond arrows from 150) and no imbuements (as the tested hunts). The tested paladin had distance 90 and magic level 23 at about 201, below this path. Spell damage uses Canary's formulas (King Aslan runs on Canary); the Barrages, too new for Canary, use their TibiaWiki base power the same way, which matched the tested paladin's damage meter (Ethereal Barrage about 44% of the damage, arrows 37%, Divine Barrage 17%). No Wheel spell augments. Area spells hit the whole pull; burst arrows hit about half the other monsters around you, diamond arrows nearly all.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull, with each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), as a share of your health (half boxes, as the tested hunts: melee in full from at most 5 monsters). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical paladin has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level about 201 to 206, distance 90, magic level 23, 9.9 minutes, December 2026: 240 kills (Hero 100, Vicious Squire 76, Renegade Knight 37, Vile Grandmaster 25, Lich 2) = 1,452 an hour, **1.65M raw XP an hour** (the kills times TibiaWiki's experience), 356k supplies (the Hunt Analyser's, burst arrows priced in) and 536k healing an hour; the loot was worth about 420k an hour at NPC prices. Healing then: `exura san` at 90%, `exura gran san` at 70%. Half boxes, no imbuements, burst arrows, Sharpshooter on. Damage meter: Ethereal Barrage 46%, arrows 36%, Divine Barrage 18%, Divine Grenade never.
- **Hero Fortress again**, the same paladin right after, level about 206 to 211, 10.8 minutes, with the healing ladder above: 249 kills (Hero 102, Vicious Squire 77, Renegade Knight 44, Vile Grandmaster 24, Lich 2) = 1,385 an hour, **1.57M raw XP an hour**, 229k supplies (about 36k of it burst arrows) and 539k healing an hour: the same healing for 37% fewer potions per kill. The loot was worth about 490k an hour at NPC prices. The model before calibration, at 208: 547 kills an hour and 250 gold of potions a kill (the hunt: 139). The first two hunts set the 2.6 pace factor and the potion cut with burst arrows.
- **Hero Fortress with diamond arrows**, the same paladin later, level about 211 to 218, 15.1 minutes, the same macro and healing: 418 kills (Hero 174, Vicious Squire 145, Renegade Knight 59, Vile Grandmaster 36, Lich 4) = 1,659 an hour, **1.86M raw XP an hour** (exactly the kills times TibiaWiki's experience), 353k supplies (about 234k of it diamond arrows) and 421k healing an hour: 34% less healing per kill than with burst arrows. The loot was worth about 650k an hour at NPC prices. The model before calibration, at 214: 649 kills an hour and 174 gold of potions a kill (the hunt: 72). This hunt confirms the 2.6 pace (2.56) and sets the potion cut with diamond arrows. The three hunts' loot was 1.2, 1.4 and 1.6 times the Global drop rates' value (the sorcerer's hunts: 1.6 and 2.0, the knight's: 2.0): rare crown items swing a short sample, so the guide keeps King Aslan's 2×.
- For comparison, in the same instance a level 235 knight made 1,526 kills and 1.70M raw XP an hour (234k supplies), and a level 214 to 225 sorcerer about 1,700 kills and 1.9M raw XP an hour (81k supplies): the other guides.

## Levels 50–100

Best safe XP: Cyclop Edron (191k). Best safe profit: Cyclop Edron (44k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (38%) | 191k | 58k | 14k | 44k | 2.2 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (65%) | 382k | 274k | 22k | 252k | 3.5 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (67%) | 376k | 192k | 30k | 162k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (56%) | 230k | 0 | 48k | -48k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (514%) | 690k | 427k | 724k | -297k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -274k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (115%) | 313k | 165k | 155k | 10k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; most profit with pulls of up to 2: 38k/h |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Stonerefiner (588k). Best safe profit: Stonerefiner (346k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (30%) | 588k | 422k | 80k | 342k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (38%) | 585k | 300k | 105k | 195k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (29%) | 341k | 0 | 50k | -50k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (26%) | 287k | 87k | 65k | 23k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (57%) | 1.06M | 558k | 217k | 342k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (273%) | 2.21M | 1.37M | 471k | 898k | 4.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (155%) | 264k | 139k | 663k | -523k | 1.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower |

## Levels 150–200

Best safe XP: Hero Fortress (1.69M). Best safe profit: Hero Fortress (542k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (40%) | 1.69M | 892k | 350k | 542k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (30%) | 1.67M | 0 | 413k | -413k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -267k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (40%) | 973k | 420k | 320k | 100k | 3.1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (30%) | 744k | 381k | 285k | 96k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (20%) | 730k | 525k | 278k | 247k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (16%) | 351k | 107k | 268k | -161k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (102%) | 1.96M | 1.47M | 456k | 1.01M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (140%) | 1.15M | 618k | 481k | 137k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (192%) | 285k | 86k | 793k | -707k | 2.7 | Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower |

## Levels 200–250

Best safe XP: Ravenous Lava Lurker (2.16M). Best safe profit: Hero Fortress (660k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (23%) | 2.16M | 0 | 434k | -434k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -268k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (31%) | 1.92M | 1.01M | 349k | 660k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (34%) | 1.28M | 622k | 327k | 296k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (23%) | 825k | 423k | 288k | 134k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (15%) | 796k | 572k | 281k | 290k | 3.3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (77%) | 2.24M | 1.68M | 454k | 1.23M | 3.1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (77%) | 747k | 395k | 690k | -295k | 1.8 | Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (106%) | 1.36M | 732k | 481k | 252k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (145%) | 467k | 141k | 788k | -647k | 2.7 | Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower |

## Levels 250–300

Best safe XP: Iksupan (1.99M). Best safe profit: Iksupan (1.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (33%) | 1.99M | 1.55M | 351k | 1.20M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (25%) | 1.95M | 1.03M | 345k | 683k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (18%) | 1.84M | 0 | 400k | -400k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -267k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 1.81M | 764k | 375k | 389k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (27%) | 1.35M | 658k | 325k | 333k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | 851k | 611k | 284k | 328k | 3.3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (80%) | 2.85M | 1.41M | 548k | 865k | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (62%) | 2.34M | 1.75M | 449k | 1.31M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (73%) | 2.26M | 1.35M | 513k | 838k | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (53%) | 2.23M | 1.45M | 485k | 963k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (65%) | 1.75M | 1.12M | 403k | 717k | 1.7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (65%) | 1.26M | 424k | 428k | -4k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (74%) | 926k | 444k | 427k | 17k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (188%) | 5.33M | 2.13M | 801k | 1.33M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (102%) | 3.82M | 2.33M | 523k | 1.80M | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (95%) | 3.77M | 1.87M | 587k | 1.28M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (121%) | 2.23M | 1.13M | 677k | 448k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (106%) | 1.07M | 504k | 619k | -115k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (110%) | 927k | 416k | 426k | -10k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 300–350

Best safe XP: Asura Mirror (3.23M). Best safe profit: Iksupan (1.26M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.23M | 1.36M | 454k | 910k | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (15%) | 2.33M | 0 | 429k | -429k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -268k/h |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (28%) | 2.06M | 1.61M | 346k | 1.26M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (21%) | 2.01M | 1.06M | 343k | 719k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (40%) | 2.00M | 1.30M | 470k | 829k | 2.0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (23%) | 1.36M | 664k | 323k | 340k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (80%) | 4.03M | 1.99M | 584k | 1.41M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (66%) | 3.04M | 1.51M | 544k | 964k | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (52%) | 2.42M | 1.81M | 445k | 1.37M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (61%) | 2.40M | 1.44M | 512k | 926k | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (72%) | 2.27M | 1.09M | 612k | 476k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (54%) | 1.88M | 1.20M | 402k | 796k | 1.7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (71%) | 1.57M | 849k | 480k | 369k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (55%) | 1.37M | 461k | 429k | 32k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (157%) | 5.66M | 2.26M | 758k | 1.50M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (85%) | 4.04M | 2.46M | 520k | 1.94M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (101%) | 2.36M | 1.19M | 673k | 521k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (89%) | 1.17M | 552k | 616k | -64k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (92%) | 1.00M | 450k | 426k | 24k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

Best safe XP: Asura Mirror (3.55M). Best safe profit: Iksupan (1.40M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (35%) | 3.55M | 1.50M | 460k | 1.04M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (13%) | 2.61M | 0 | 432k | -432k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -267k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (38%) | 2.56M | 1.66M | 487k | 1.18M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (24%) | 2.24M | 1.75M | 351k | 1.40M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (18%) | 2.17M | 1.14M | 346k | 798k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (19%) | 1.44M | 702k | 327k | 375k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (73%) | 4.36M | 2.66M | 524k | 2.13M | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (68%) | 4.29M | 2.12M | 586k | 1.54M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (57%) | 3.29M | 1.64M | 550k | 1.09M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (44%) | 2.65M | 1.98M | 449k | 1.53M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (53%) | 2.62M | 1.57M | 518k | 1.05M | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (62%) | 2.47M | 1.18M | 616k | 567k | 2.0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (47%) | 1.97M | 1.26M | 402k | 855k | 1.7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 1.72M | 926k | 484k | 442k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (47%) | 1.49M | 503k | 431k | 71k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (76%) | 1.28M | 604k | 618k | -14k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (135%) | 6.07M | 2.42M | 748k | 1.68M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (87%) | 2.57M | 1.30M | 680k | 618k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (89%) | 2.44M | 1.09M | 599k | 494k | 2.6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 400–450

Best safe XP: Asura Mirror (4.00M). Best safe profit: Were Lions (1.57M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 4.00M | 1.69M | 457k | 1.23M | 3.5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 1.25M | 755k | 399k | 356k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (68%) | 4.74M | 2.88M | 524k | 2.36M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (74%) | 4.62M | 2.86M | 499k | 2.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (60%) | 4.51M | 2.23M | 584k | 1.65M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (70%) | 4.27M | 2.03M | 599k | 1.44M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (67%) | 4.16M | 2.09M | 571k | 1.52M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (55%) | 3.66M | 1.82M | 560k | 1.26M | 3.2 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (56%) | 3.17M | 1.92M | 577k | 1.34M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (79%) | 2.87M | 1.77M | 618k | 1.15M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (66%) | 2.82M | 1.58M | 619k | 956k | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (54%) | 2.38M | 1.62M | 585k | 1.04M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (64%) | 1.51M | 872k | 463k | 410k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (57%) | 1.25M | 753k | 440k | 313k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (57%) | 1.00M | 655k | 438k | 217k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (87%) | 4.25M | 2.52M | 626k | 1.90M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (99%) | 3.10M | 1.77M | 856k | 913k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Asura Mirror (4.20M). Best safe profit: Were Lions (1.65M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 4.20M | 1.78M | 433k | 1.34M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (36%) | 3.10M | 2.01M | 492k | 1.52M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 1.33M | 805k | 400k | 405k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (60%) | 5.79M | 2.87M | 609k | 2.26M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (60%) | 4.93M | 3.00M | 521k | 2.48M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (66%) | 4.62M | 2.86M | 492k | 2.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (61%) | 4.59M | 2.30M | 567k | 1.74M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (77%) | 4.45M | 2.64M | 625k | 2.02M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (63%) | 4.44M | 2.11M | 596k | 1.52M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (50%) | 3.30M | 2.00M | 575k | 1.42M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (71%) | 2.97M | 1.83M | 614k | 1.22M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (59%) | 2.93M | 1.63M | 616k | 1.02M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (48%) | 2.49M | 1.70M | 584k | 1.11M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (57%) | 1.60M | 922k | 463k | 459k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (51%) | 1.31M | 788k | 439k | 349k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (51%) | 1.06M | 694k | 439k | 255k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (91%) | 3.32M | 1.89M | 874k | 1.02M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Asura Mirror (4.40M). Best safe profit: Were Lions (1.81M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (34%) | 4.40M | 1.86M | 429k | 1.43M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 3.70M | 1.84M | 541k | 1.30M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 2.33M | 1.41M | 526k | 882k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 1.32M | 903k | 426k | 477k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (54%) | 6.03M | 2.99M | 602k | 2.38M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (54%) | 5.09M | 3.10M | 517k | 2.58M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (55%) | 4.76M | 2.39M | 563k | 1.83M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (59%) | 4.67M | 2.89M | 487k | 2.40M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (57%) | 4.63M | 2.21M | 594k | 1.61M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (70%) | 4.61M | 2.73M | 619k | 2.11M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (53%) | 3.96M | 2.39M | 578k | 1.82M | 4.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (59%) | 3.49M | 1.95M | 642k | 1.30M | 2.8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (62%) | 3.28M | 1.89M | 652k | 1.24M | 2.2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (64%) | 3.13M | 1.93M | 614k | 1.31M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (56%) | 2.40M | 1.45M | 568k | 879k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (46%) | 1.11M | 729k | 438k | 290k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (82%) | 3.49M | 1.99M | 854k | 1.14M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Asura Mirror (4.49M). Best safe profit: Were Lions (1.89M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (31%) | 4.49M | 1.90M | 428k | 1.47M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 4.07M | 2.02M | 551k | 1.47M | 3.2 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (39%) | 3.37M | 2.04M | 565k | 1.47M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 2.69M | 1.84M | 580k | 1.26M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (34%) | 2.42M | 1.46M | 526k | 938k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (49%) | 6.20M | 3.07M | 601k | 2.47M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (49%) | 5.29M | 3.22M | 515k | 2.70M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 5.15M | 2.58M | 564k | 2.02M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (51%) | 4.82M | 2.30M | 592k | 1.71M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (63%) | 4.77M | 2.83M | 617k | 2.21M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (54%) | 4.75M | 2.94M | 483k | 2.46M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (75%) | 3.65M | 2.09M | 846k | 1.24M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (53%) | 3.62M | 2.02M | 639k | 1.38M | 2.8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (57%) | 3.41M | 1.96M | 651k | 1.31M | 2.2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (58%) | 3.26M | 2.00M | 613k | 1.39M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (51%) | 2.50M | 1.51M | 567k | 940k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (42%) | 1.17M | 764k | 439k | 325k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (5.25M). Best safe profit: Prison -3 (2.33M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.25M | 2.60M | 575k | 2.02M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 4.64M | 2.83M | 494k | 2.33M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (29%) | 4.61M | 1.95M | 423k | 1.52M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 4.02M | 2.02M | 523k | 1.49M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (38%) | 3.72M | 2.25M | 571k | 1.68M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 2.81M | 1.92M | 580k | 1.34M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.64M | 1.59M | 528k | 1.07M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (38%) | 1.52M | 916k | 439k | 477k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 1.22M | 797k | 438k | 359k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (79%) | 7.15M | 2.86M | 704k | 2.15M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (51%) | 5.39M | 2.57M | 597k | 1.97M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (58%) | 4.93M | 2.92M | 614k | 2.31M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (49%) | 4.84M | 3.00M | 479k | 2.52M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (68%) | 3.79M | 2.16M | 842k | 1.32M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 3.74M | 2.09M | 638k | 1.45M | 2.8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (52%) | 3.54M | 2.04M | 650k | 1.39M | 2.2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (53%) | 3.35M | 2.06M | 609k | 1.45M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Prison -3 (5.36M). Best safe profit: Prison -3 (2.76M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 5.36M | 3.26M | 508k | 2.76M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 5.34M | 2.64M | 569k | 2.07M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (27%) | 4.71M | 1.99M | 421k | 1.57M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 4.63M | 2.21M | 571k | 1.64M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 4.58M | 2.30M | 539k | 1.76M | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (35%) | 3.83M | 2.31M | 569k | 1.74M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.52M | 2.40M | 615k | 1.79M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 2.79M | 1.69M | 524k | 1.16M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 1.95M | 1.12M | 464k | 657k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 1.65M | 923k | 430k | 493k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 1.60M | 962k | 440k | 522k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (35%) | 1.28M | 839k | 440k | 399k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 7.31M | 2.92M | 696k | 2.22M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (54%) | 5.11M | 3.03M | 611k | 2.42M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (46%) | 5.09M | 3.15M | 473k | 2.68M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (63%) | 3.96M | 2.26M | 841k | 1.42M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (49%) | 3.49M | 2.15M | 608k | 1.54M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (6.76M). Best safe profit: Prison -3 (2.98M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 6.76M | 3.35M | 589k | 2.76M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 5.72M | 3.48M | 506k | 2.98M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (39%) | 5.41M | 2.72M | 553k | 2.16M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.25M | 2.50M | 583k | 1.92M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (25%) | 4.78M | 2.02M | 419k | 1.60M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (38%) | 4.70M | 1.59M | 638k | 948k | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (38%) | 4.52M | 2.73M | 571k | 2.16M | 4.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (37%) | 3.65M | 2.49M | 613k | 1.87M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 3.48M | 1.94M | 607k | 1.33M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 2.99M | 1.81M | 533k | 1.27M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 2.80M | 1.69M | 567k | 1.12M | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 2.03M | 1.17M | 465k | 706k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (33%) | 1.32M | 867k | 439k | 428k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (68%) | 7.51M | 3.00M | 692k | 2.31M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | 5.23M | 3.10M | 608k | 2.49M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 4.08M | 2.33M | 839k | 1.49M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (53%) | 3.80M | 2.34M | 599k | 1.74M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (6.89M). Best safe profit: Prison -3 (3.07M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 6.89M | 3.41M | 583k | 2.83M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (36%) | 5.88M | 3.58M | 504k | 3.07M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 5.73M | 2.88M | 551k | 2.33M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 5.44M | 2.59M | 582k | 2.01M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | 5.14M | 3.18M | 463k | 2.72M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (23%) | 4.90M | 2.07M | 417k | 1.65M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | 4.85M | 2.93M | 573k | 2.36M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 4.11M | 2.29M | 632k | 1.66M | 2.8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (34%) | 3.72M | 2.54M | 610k | 1.93M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 3.08M | 1.86M | 532k | 1.33M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 3.07M | 1.85M | 572k | 1.28M | 2.2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 2.97M | 1.95M | 645k | 1.30M | 2.2 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (40%) | 2.23M | 1.37M | 475k | 898k | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (34%) | 2.09M | 1.21M | 463k | 743k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (63%) | 7.73M | 3.09M | 689k | 2.40M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (57%) | 5.89M | 3.49M | 630k | 2.86M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (55%) | 4.23M | 2.41M | 836k | 1.58M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (7.05M). Best safe profit: Prison -3 (3.19M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 7.05M | 3.49M | 581k | 2.91M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 6.12M | 2.92M | 582k | 2.34M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 6.06M | 3.69M | 501k | 3.19M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (59%) | 7.90M | 3.15M | 682k | 2.47M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (54%) | 6.05M | 3.59M | 626k | 2.96M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (65%) | 3.99M | 644k | 865k | -221k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (103%) | 6.45M | 3.94M | 1.11M | 2.83M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (128%) | 6.00M | 3.81M | 1.82M | 1.99M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (142%) | 5.65M | 3.82M | 1.81M | 2.01M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (148%) | 5.06M | 4.03M | 2.37M | 1.66M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (141%) | 4.83M | 2.58M | 2.05M | 521k | 2.7 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (101%) | 4.67M | 2.72M | 1.21M | 1.51M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (101%) | 4.14M | 2.10M | 1.60M | 502k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (119%) | 2.98M | 1.64M | 1.98M | -336k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -258k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (111%) | 2.14M | 1.35M | 955k | 396k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (7.27M). Best safe profit: Prison -3 (3.25M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (32%) | 7.27M | 3.60M | 577k | 3.02M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (36%) | 6.30M | 3.00M | 580k | 2.42M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | 6.16M | 3.75M | 498k | 3.25M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (56%) | 8.13M | 3.25M | 678k | 2.57M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (51%) | 6.19M | 3.67M | 622k | 3.05M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (62%) | 4.14M | 668k | 867k | -199k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (97%) | 6.63M | 4.05M | 1.08M | 2.97M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (120%) | 6.18M | 3.92M | 1.80M | 2.12M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (135%) | 6.02M | 3.21M | 2.52M | 691k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (134%) | 5.85M | 3.96M | 1.79M | 2.16M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (140%) | 5.25M | 4.17M | 2.35M | 1.82M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (95%) | 4.82M | 2.81M | 1.19M | 1.61M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (95%) | 4.28M | 2.17M | 1.58M | 597k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (112%) | 3.08M | 1.69M | 1.95M | -254k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -217k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (104%) | 2.23M | 1.41M | 943k | 464k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (7.68M). Best safe profit: Prison -3 (3.45M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 7.68M | 3.80M | 586k | 3.22M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (34%) | 6.62M | 3.15M | 586k | 2.57M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (31%) | 6.51M | 3.96M | 511k | 3.45M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (32%) | 6.40M | 3.21M | 552k | 2.66M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (53%) | 8.45M | 3.37M | 684k | 2.69M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (58%) | 4.28M | 690k | 870k | -180k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (92%) | 6.92M | 4.23M | 1.08M | 3.15M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (114%) | 6.44M | 4.09M | 1.80M | 2.28M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (128%) | 6.29M | 3.35M | 2.53M | 822k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (127%) | 6.09M | 4.12M | 1.79M | 2.32M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (132%) | 5.45M | 4.34M | 2.35M | 1.98M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (90%) | 5.02M | 2.93M | 1.19M | 1.73M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (90%) | 4.45M | 2.26M | 1.57M | 689k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (105%) | 3.21M | 1.76M | 1.95M | -181k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (98%) | 2.32M | 1.47M | 932k | 533k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (7.84M). Best safe profit: Prison -3 (3.55M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (29%) | 7.84M | 3.88M | 583k | 3.30M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (33%) | 6.80M | 3.24M | 585k | 2.66M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (29%) | 6.66M | 4.05M | 503k | 3.55M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (30%) | 6.58M | 3.30M | 552k | 2.75M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (50%) | 8.59M | 3.43M | 679k | 2.75M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (55%) | 4.40M | 710k | 870k | -160k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (87%) | 7.11M | 4.35M | 1.07M | 3.27M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (108%) | 6.62M | 4.21M | 1.79M | 2.41M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (121%) | 6.46M | 3.45M | 2.51M | 933k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (120%) | 6.28M | 4.25M | 1.79M | 2.46M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (125%) | 5.64M | 4.48M | 2.35M | 2.13M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (85%) | 5.18M | 3.02M | 1.19M | 1.83M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (85%) | 4.61M | 2.34M | 1.57M | 772k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (100%) | 3.32M | 1.83M | 1.95M | -119k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (93%) | 2.41M | 1.52M | 929k | 594k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Winter Court (7.94M). Best safe profit: Prison -3 (3.68M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (27%) | 7.94M | 3.93M | 577k | 3.35M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (31%) | 6.95M | 3.31M | 582k | 2.73M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (27%) | 6.86M | 4.18M | 501k | 3.68M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (29%) | 6.68M | 3.35M | 549k | 2.80M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (48%) | 8.75M | 3.49M | 672k | 2.82M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (52%) | 4.51M | 728k | 868k | -140k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (82%) | 7.32M | 4.47M | 1.05M | 3.42M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (102%) | 6.81M | 4.33M | 1.77M | 2.55M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (115%) | 6.67M | 3.56M | 2.49M | 1.07M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (114%) | 6.46M | 4.37M | 1.76M | 2.61M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (119%) | 5.79M | 4.60M | 2.32M | 2.29M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (81%) | 5.31M | 3.10M | 1.16M | 1.93M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (81%) | 4.74M | 2.41M | 1.54M | 866k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (95%) | 3.42M | 1.88M | 1.92M | -39k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (89%) | 2.49M | 1.57M | 909k | 662k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Gazer Spectre** (from level 50): no numbers below level 100: below it the typical paladin can't kill its monsters: they take 28% of physical and holy damage.
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu and spell list (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, arrows, spells and the 15.25 vocation changes (Barrages, stances).
- TibiaQA (citing the 15.25 news): the Barrages' area.
- Canary (open-source server): spawns, monster attacks and resistances, spell damage formulas, Divine Grenade's Wheel requirement.
- tibiamaps.io for the links.
