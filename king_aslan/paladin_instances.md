# King Aslan instanced hunts: paladin (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo paladin makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a paladin and calibrated on four tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical paladin handles safely: 50: 266k (Cyclop Edron); 100: 1.44M (Hero Fortress); 150: 1.99M (Hero Fortress); 200: 2.52M (Ravenous Lava Lurker); 250: 4.16M (Asura Mirror); 300: 4.33M (Asura Mirror); 400: 5.22M (Winter Court); 500: 7.09M (Winter Court); 600: 7.57M (Winter Court); 800: 8.36M (Winter Court); 1000: 10.52M (Nagas).
- **Danger:** a paladin has about two-thirds of a knight's health. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested paladin hunted the Hero instance at about levels 201 to 227, where it shows as Safe (about 13%).
- **Positioning:** the numbers assume at most 4 monsters next to you (a half box against a wall holds 5, a corner box 3). Kiting (walking with the pull behind you) takes less damage than any box: use it where an instance shows as Hard.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Ethereal Barrage (`exori dir moe`, from level 60) > Divine Caldera (`exevo mas san`, from 50). Caldera hits everything within 3 squares of you, so it fits boxes. In tested A/Bs at levels 294 and 301 (Hero instance, half boxes) it beat Divine Barrage (`exori dir san`) by 2.5% to 7% raw XP.
  - Six or more: Divine Grenade (`exevo tempo mas san`) first, **from level 300 only**. King Aslan's spell list shows it at level 1, but the spell also needs a Wheel of Destiny Revelation stage (250 points in one quadrant, about level 300); without it, it doesn't cast. The tested paladin never cast it at levels 201 to 211.
  - One monster: Ethereal Spear (`exori con`).
  - Stance: Sharpshooter (`utori con`) on: 32% more distance fighting.
  - Healing: `exura` at 90% health, `exura gran` at 80%, `exura gran san` at 50%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. In the tested hunts this ladder used 37% fewer potions per kill than `exura san` at 90% and `exura gran san` at 70%, for the same healing: `exura` heals the most per mana.
  - Kiting with the pull spread out: Caldera only reaches what's next to you, so Divine Barrage (`exori dir san`, from 70), cast on the target, does more there.
- **Arrows:** one shot every 2 seconds, all hunt (1,800 an hour).
  - Below level 150: burst arrows. They're conjured (`exevo con flam`), so they cost no gold here. The Hunt Analyser still prices them (about 36k an hour), so its supplies show more than this guide.
  - From level 150: diamond arrows, 130 gold each at NPCs: 234k an hour in Supplies/h. They hit harder and hit 21 squares around the target instead of 9, so kills come faster and you take less damage per kill. In the Hero instance at 214 they give **about 19% more raw XP** (1.91M against 1.61M an hour) for **about 75k less profit an hour** (232k against 305k, at the tested hunts' loot, below the tables' 2×). The tested hunts agree: 1,659 and 2,057 kills an hour with diamond arrows against 1,385 with burst arrows, and a bit less profit at NPC prices (about 270k against 295k an hour, burst arrows free).
- **No imbuements in the numbers** (as the tested hunts): a Void imbuement's mana leech lowers the supplies.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.7 times slower than a tested paladin at about levels 201 to 227 (four Hero hunts, 42 minutes, distance 90, magic level 23) and 3.4 times slower at 301 (distance 104 with gear, magic level 27, Caldera), with the macro casting every 2 seconds, area looting, a dense private instance. The guide uses the average of the two, 3.0: kills, XP, loot and supplies per hour are 3.0 times the model's, as far as the respawn allows, so the numbers read a bit high near 210 and low near 300. The model also spent more potions per kill than the hunts with the healing above: 242 gold against 139 with burst arrows, about 166 against 80 with diamond arrows at 214 to 225 and 132 against 77 at 301. So potions are cut to 57% below level 150 and to 53% from 150.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical paladin: distance fighting on the public guides' skill path (97 at 200, 107 at 600, 115 at 1000), magic level 30 at 200, then about one level per 50 (35 at 400, 45 at 1000), the public estimates' paladin gear, the Wheel of Destiny's health, a rift bow with burst arrows (diamond arrows from 150) and no imbuements (as the tested hunts). The tested paladin had distance 90 and magic level 23 at about 201, below this path. Spell damage uses Canary's formulas (King Aslan runs on Canary); the Barrages, too new for Canary, use their TibiaWiki base power the same way, which matched the tested paladin's damage meter (Ethereal Barrage about 44% of the damage, arrows 37%, Divine Barrage 17%). Divine Caldera is in Canary, but its formula there reads weaker than Divine Barrage while the tested hunts found it stronger, so it uses its TibiaWiki base power (150) the same way. No Wheel spell augments. Area spells hit the whole pull; burst arrows hit about half the other monsters around you, diamond arrows nearly all.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura gran san`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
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
- **Hero Fortress again**, the same paladin right after, level about 206 to 211, 10.8 minutes, with the healing ladder above: 249 kills (Hero 102, Vicious Squire 77, Renegade Knight 44, Vile Grandmaster 24, Lich 2) = 1,385 an hour, **1.57M raw XP an hour**, 229k supplies (about 36k of it burst arrows) and 539k healing an hour: the same healing for 37% fewer potions per kill. The loot was worth about 490k an hour at NPC prices. The model before calibration, at 208: 547 kills an hour and 242 gold of potions a kill (the hunt: 139). It sets the potion cut with burst arrows.
- **Hero Fortress with diamond arrows**, the same paladin later, level about 211 to 218, 15.1 minutes, the same macro and healing: 418 kills (Hero 174, Vicious Squire 145, Renegade Knight 59, Vile Grandmaster 36, Lich 4) = 1,659 an hour, **1.86M raw XP an hour** (exactly the kills times TibiaWiki's experience), 353k supplies (about 234k of it diamond arrows) and 421k healing an hour: 34% less healing per kill than with burst arrows. The loot was worth about 650k an hour at NPC prices. The model before calibration, at 214: 649 kills an hour and 168 gold of potions a kill (the hunt: 72).
- **Hero Fortress, fully focused**, the same paladin after another 15-minute hunt (its numbers were lost), level about 225 to 227, 6.3 minutes, the same setup: 216 kills (Hero 84, Vicious Squire 81, Renegade Knight 31, Vile Grandmaster 18, Lich 2) = 2,057 an hour, **2.28M raw XP an hour** (exactly the kills times TibiaWiki's experience), 432k supplies (about 234k of it diamond arrows) and 501k healing an hour; the loot was worth about 636k an hour at NPC prices. The model before calibration, at 225: 655 kills an hour and 164 gold of potions a kill (the hunt: 96). The four hunts, each weighted by its time, set the level-210 point of the pace, 2.7 (this one alone: 3.1); the two diamond hunts set the potion cut with diamond arrows. The four hunts' loot was 1.2, 1.4, 1.6 and 1.3 times the Global drop rates' value (the sorcerer's hunts: 1.6 and 2.0, the knight's: 2.0): rare crown items swing a short sample, so the guide keeps King Aslan's 2×.
- **Hero Fortress at levels 294 and 301** (distance 99, 104 with gear; magic level 26 to 27), December 9, diamond arrows, half boxes: at 294, Ethereal Barrage then Divine Barrage on 2+, 5.1 minutes, 2,338 kills and **2.62M raw XP an hour**; Ethereal Barrage then Divine Caldera on 2+, 5.1 minutes, 2,404 kills and **2.69M** (healing 501k against 448k an hour). At 301, Caldera on 2+, 10.5 minutes: 426 kills (Hero 177, Vicious Squire 148, Renegade Knight 61, Vile Grandmaster 36, Lich 4) = 2,446 an hour, **2.74M raw XP an hour**, 422k supplies (about 234k of it diamond arrows) and 450k healing an hour, loot about 1.1M an hour at NPC prices; Caldera on 4+ with Divine Barrage on 2+ below it, 11.4 minutes: 2,295 kills and 2.56M raw XP an hour, 196 supplies a kill against 172. The model before calibration, at 301: 714 kills an hour and 132 gold of potions a kill (the hunt: 77). The 301 Caldera hunt sets the level-300 point.
- For comparison, in the same instance a level 235 knight made 1,526 kills and 1.70M raw XP an hour (234k supplies), and a level 214 to 225 sorcerer about 1,700 kills and 1.9M raw XP an hour (81k supplies): the other guides.

## Levels 50–100

Best safe XP: Cyclop Edron (266k). Best safe profit: Cyclop Edron (19k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (35%) | 266k | 81k | 62k | 19k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (50%) | 532k | 273k | 89k | 184k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (45%) | 507k | 364k | 74k | 290k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (41%) | 268k | 0 | 56k | -56k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (481%) | 1.30M | 806k | 803k | 3k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (96%) | 593k | 312k | 246k | 67k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Hero Fortress (1.44M). Best safe profit: Hero Fortress (534k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (29%) | 1.44M | 760k | 227k | 534k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (23%) | 1.41M | 0 | 329k | -329k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -60k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (20%) | 716k | 367k | 100k | 267k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (14%) | 689k | 495k | 88k | 407k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (12%) | 339k | 103k | 71k | 33k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (225%) | 2.63M | 1.63M | 522k | 1.11M | 4.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (116%) | 379k | 201k | 762k | -562k | 1.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower |

## Levels 150–200

Best safe XP: Hero Fortress (1.99M). Best safe profit: Hero Fortress (651k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (18%) | 1.99M | 1.05M | 396k | 651k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (15%) | 1.85M | 0 | 477k | -477k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -284k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | 1.31M | 637k | 373k | 265k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (14%) | 867k | 444k | 306k | 138k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | 850k | 611k | 297k | 314k | 3.3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (71%) | 2.33M | 1.74M | 553k | 1.19M | 3.1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (71%) | 745k | 394k | 907k | -513k | 1.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower; most profit one group at a time: -420k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (109%) | 1.35M | 729k | 587k | 143k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (161%) | 451k | 136k | 1.06M | -920k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower |

## Levels 200–250

Best safe XP: Ravenous Lava Lurker (2.52M). Best safe profit: Hero Fortress (791k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (11%) | 2.52M | 0 | 522k | -522k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -285k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (14%) | 2.25M | 1.18M | 394k | 791k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.44M | 700k | 363k | 337k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (11%) | 961k | 492k | 311k | 181k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (7%) | 925k | 665k | 302k | 363k | 3.3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (49%) | 2.64M | 1.98M | 549k | 1.43M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (78%) | 1.62M | 875k | 588k | 287k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (49%) | 967k | 511k | 898k | -387k | 1.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower; most profit one group at a time: -313k/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (118%) | 685k | 207k | 1.05M | -842k | 2.7 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower |

## Levels 250–300

Best safe XP: Asura Mirror (4.16M). Best safe profit: Were Lions (1.51M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.16M | 1.76M | 521k | 1.24M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (37%) | 2.80M | 1.82M | 609k | 1.21M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (38%) | 2.74M | 2.05M | 543k | 1.51M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (9%) | 2.69M | 0 | 517k | -517k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -284k/h |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (17%) | 2.34M | 1.82M | 400k | 1.42M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | 2.29M | 1.21M | 388k | 822k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (39%) | 1.83M | 1.10M | 526k | 572k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.49M | 729k | 358k | 371k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | 4.53M | 2.76M | 636k | 2.12M | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (68%) | 4.43M | 2.19M | 725k | 1.47M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (56%) | 3.39M | 1.68M | 689k | 992k | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (41%) | 2.08M | 1.33M | 479k | 850k | 1.7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 1.75M | 945k | 587k | 358k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (42%) | 1.47M | 495k | 521k | -26k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (50%) | 1.08M | 518k | 520k | -2k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (165%) | 6.27M | 2.51M | 1.05M | 1.46M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (97%) | 2.69M | 1.36M | 877k | 483k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (94%) | 2.21M | 990k | 721k | 269k | 2.2 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (82%) | 1.35M | 638k | 785k | -146k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |

## Levels 300–350

Best safe XP: Asura Mirror (4.33M). Best safe profit: Were Lions (1.62M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (33%) | 4.33M | 1.83M | 516k | 1.32M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 3.06M | 1.52M | 651k | 871k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (30%) | 3.02M | 1.96M | 604k | 1.36M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (31%) | 2.88M | 2.15M | 537k | 1.62M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (8%) | 2.73M | 0 | 514k | -514k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -285k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (34%) | 2.69M | 1.61M | 619k | 991k | 2.2 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (14%) | 2.41M | 1.88M | 394k | 1.49M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (9%) | 2.36M | 1.24M | 386k | 856k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (34%) | 2.20M | 1.40M | 479k | 924k | 1.7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 1.59M | 537k | 522k | 15k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (75%) | 4.78M | 2.96M | 609k | 2.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (62%) | 4.77M | 2.91M | 630k | 2.28M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (56%) | 4.73M | 2.34M | 722k | 1.62M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (80%) | 2.86M | 1.45M | 872k | 575k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (79%) | 2.65M | 1.19M | 746k | 443k | 2.6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (50%) | 1.89M | 1.02M | 588k | 433k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (68%) | 1.47M | 693k | 781k | -88k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (41%) | 1.18M | 565k | 519k | 47k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (137%) | 6.69M | 2.67M | 997k | 1.68M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

## Levels 350–400

Best safe XP: Asura Mirror (4.77M). Best safe profit: Were Lions (1.86M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (28%) | 4.77M | 2.02M | 523k | 1.49M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 3.89M | 1.93M | 691k | 1.24M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (25%) | 3.33M | 2.16M | 610k | 1.55M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (37%) | 3.19M | 2.39M | 534k | 1.86M | 3.4 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (34%) | 3.08M | 1.85M | 646k | 1.20M | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (7%) | 3.04M | 0 | 520k | -520k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -284k/h |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (12%) | 2.61M | 2.04M | 403k | 1.63M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (8%) | 2.54M | 1.34M | 390k | 951k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (28%) | 2.34M | 1.50M | 477k | 1.02M | 1.7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (29%) | 1.75M | 590k | 525k | 65k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (35%) | 1.29M | 618k | 519k | 99k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (55%) | 6.38M | 3.16M | 765k | 2.39M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (63%) | 5.30M | 3.28M | 617k | 2.66M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (52%) | 5.15M | 3.13M | 636k | 2.50M | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (68%) | 3.10M | 1.57M | 882k | 687k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (67%) | 2.87M | 1.29M | 753k | 535k | 2.6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (43%) | 2.03M | 1.09M | 569k | 525k | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (58%) | 1.61M | 759k | 786k | -27k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (117%) | 7.15M | 2.86M | 977k | 1.88M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

## Levels 400–450

Best safe XP: Winter Court (5.22M). Best safe profit: Prison -3 (2.28M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 5.22M | 2.58M | 722k | 1.86M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (24%) | 4.85M | 2.05M | 517k | 1.53M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 4.75M | 2.89M | 609k | 2.28M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.42M | 2.19M | 698k | 1.50M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | 3.73M | 2.26M | 727k | 1.53M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 2.81M | 1.92M | 745k | 1.17M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (30%) | 2.46M | 1.49M | 662k | 826k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 1.46M | 880k | 540k | 340k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (55%) | 5.38M | 3.33M | 606k | 2.72M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (49%) | 5.22M | 2.62M | 708k | 1.91M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (52%) | 5.09M | 2.42M | 760k | 1.66M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (70%) | 5.02M | 2.98M | 797k | 2.18M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (63%) | 3.40M | 2.09M | 787k | 1.30M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 3.34M | 1.86M | 798k | 1.07M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (48%) | 1.77M | 1.02M | 571k | 448k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (41%) | 1.17M | 765k | 536k | 230k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (83%) | 3.77M | 2.15M | 1.12M | 1.03M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Prison -3 (5.56M). Best safe profit: Prison -3 (2.76M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 5.56M | 3.39M | 630k | 2.76M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 5.56M | 2.75M | 720k | 2.03M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (21%) | 4.96M | 2.10M | 513k | 1.58M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 4.73M | 2.25M | 734k | 1.52M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (33%) | 4.52M | 2.24M | 688k | 1.56M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (36%) | 4.29M | 2.15M | 658k | 1.49M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (35%) | 3.88M | 2.35M | 725k | 1.62M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 2.93M | 2.00M | 743k | 1.26M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.75M | 1.66M | 660k | 1.00M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 1.59M | 889k | 523k | 366k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 1.53M | 920k | 538k | 382k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (36%) | 1.24M | 809k | 537k | 273k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (48%) | 5.43M | 3.36M | 598k | 2.76M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | 5.24M | 3.11M | 794k | 2.32M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (73%) | 3.97M | 2.27M | 1.10M | 1.17M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (55%) | 3.53M | 2.17M | 783k | 1.39M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (42%) | 1.87M | 1.08M | 572k | 505k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Winter Court (7.09M). Best safe profit: Prison -3 (3.05M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 7.09M | 3.51M | 745k | 2.77M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 6.04M | 3.68M | 627k | 3.05M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 5.64M | 2.83M | 698k | 2.13M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (18%) | 5.19M | 2.19M | 509k | 1.68M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 4.93M | 2.35M | 730k | 1.62M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 4.91M | 3.04M | 589k | 2.45M | 4.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 4.85M | 1.64M | 837k | 799k | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (38%) | 4.66M | 2.82M | 711k | 2.11M | 4.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (37%) | 3.78M | 2.58M | 800k | 1.78M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 3.63M | 2.02M | 792k | 1.23M | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.98M | 1.80M | 669k | 1.13M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 1.98M | 1.14M | 572k | 567k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (32%) | 1.62M | 977k | 539k | 438k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (32%) | 1.30M | 851k | 535k | 316k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (55%) | 5.46M | 3.24M | 789k | 2.45M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (65%) | 4.16M | 2.38M | 1.10M | 1.28M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (49%) | 3.71M | 2.28M | 783k | 1.50M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Winter Court (7.35M). Best safe profit: Prison -3 (3.18M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 7.35M | 3.64M | 740k | 2.90M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 6.24M | 3.80M | 625k | 3.18M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 6.18M | 2.94M | 757k | 2.19M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (37%) | 6.06M | 3.04M | 698k | 2.34M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 5.57M | 3.45M | 584k | 2.86M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (16%) | 5.36M | 2.26M | 505k | 1.76M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (37%) | 5.06M | 3.06M | 714k | 2.34M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 4.27M | 2.38M | 825k | 1.56M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 3.87M | 2.64M | 793k | 1.84M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 3.11M | 1.87M | 730k | 1.14M | 2.2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 3.10M | 1.87M | 669k | 1.21M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 3.06M | 2.00M | 841k | 1.16M | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (34%) | 2.08M | 1.20M | 573k | 624k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 8.23M | 3.29M | 935k | 2.35M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | 5.63M | 3.34M | 785k | 2.56M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 4.35M | 2.49M | 1.09M | 1.39M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (51%) | 4.04M | 2.48M | 760k | 1.72M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (7.57M). Best safe profit: Prison -3 (3.28M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 7.57M | 3.75M | 733k | 3.01M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 6.44M | 3.07M | 746k | 2.32M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (33%) | 6.41M | 3.90M | 630k | 3.27M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 6.24M | 3.13M | 692k | 2.44M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (35%) | 5.83M | 3.61M | 579k | 3.03M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (14%) | 5.37M | 2.27M | 500k | 1.77M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (34%) | 5.20M | 3.14M | 710k | 2.43M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 4.84M | 2.70M | 861k | 1.84M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 4.20M | 2.42M | 844k | 1.57M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 4.18M | 2.85M | 779k | 2.07M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (40%) | 3.97M | 2.44M | 776k | 1.67M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 3.81M | 2.49M | 919k | 1.57M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 3.31M | 1.99M | 733k | 1.26M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 3.24M | 1.96M | 671k | 1.29M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (67%) | 8.44M | 3.37M | 925k | 2.45M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (45%) | 5.78M | 3.43M | 778k | 2.65M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (54%) | 4.52M | 2.58M | 1.09M | 1.49M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (7.77M). Best safe profit: Prison -3 (3.38M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 7.77M | 3.85M | 728k | 3.12M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (34%) | 6.68M | 3.18M | 743k | 2.44M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (28%) | 6.56M | 4.00M | 615k | 3.38M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (30%) | 6.44M | 3.23M | 689k | 2.54M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (32%) | 5.98M | 3.70M | 568k | 3.13M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 5.63M | 1.90M | 831k | 1.07M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (31%) | 5.41M | 3.27M | 708k | 2.56M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (36%) | 4.98M | 2.78M | 856k | 1.92M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (36%) | 4.36M | 2.51M | 843k | 1.67M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (35%) | 4.34M | 2.96M | 776k | 2.19M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (37%) | 4.12M | 2.53M | 773k | 1.76M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (36%) | 3.93M | 2.58M | 916k | 1.66M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 3.52M | 2.12M | 730k | 1.39M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (29%) | 3.37M | 2.03M | 670k | 1.36M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (61%) | 8.67M | 3.46M | 915k | 2.55M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (52%) | 6.60M | 3.91M | 811k | 3.10M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (49%) | 4.70M | 2.69M | 1.09M | 1.60M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (7.94M). Best safe profit: Prison -3 (3.50M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (26%) | 7.94M | 3.93M | 723k | 3.21M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (32%) | 6.80M | 3.24M | 737k | 2.50M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (26%) | 6.76M | 4.11M | 614k | 3.50M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (28%) | 6.62M | 3.32M | 687k | 2.64M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (38%) | 6.12M | 3.63M | 770k | 2.86M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (30%) | 5.99M | 3.71M | 563k | 3.14M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (32%) | 5.71M | 1.92M | 824k | 1.10M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (29%) | 5.54M | 3.35M | 705k | 2.64M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (33%) | 5.13M | 2.86M | 854k | 2.01M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (33%) | 4.52M | 2.60M | 845k | 1.76M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (39%) | 4.48M | 2.75M | 754k | 2.00M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (32%) | 4.45M | 3.04M | 773k | 2.26M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 4.35M | 2.85M | 947k | 1.90M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (40%) | 3.94M | 2.25M | 981k | 1.27M | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (36%) | 3.64M | 2.20M | 730k | 1.47M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (27%) | 3.49M | 2.11M | 671k | 1.44M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (57%) | 8.88M | 3.55M | 911k | 2.64M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (8.06M). Best safe profit: Prison -3 (3.59M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (24%) | 8.06M | 3.99M | 715k | 3.28M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (29%) | 7.01M | 3.34M | 734k | 2.61M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (24%) | 6.90M | 4.20M | 608k | 3.59M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (26%) | 6.78M | 3.40M | 681k | 2.72M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (36%) | 6.36M | 3.77M | 771k | 3.00M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 6.15M | 3.54M | 951k | 2.59M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (27%) | 5.99M | 3.71M | 556k | 3.15M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (30%) | 5.88M | 1.98M | 819k | 1.16M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (26%) | 5.72M | 3.46M | 703k | 2.75M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 5.47M | 3.05M | 839k | 2.21M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (40%) | 4.92M | 2.81M | 1.08M | 1.73M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (30%) | 4.61M | 3.14M | 771k | 2.37M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (36%) | 4.56M | 2.81M | 745k | 2.06M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (35%) | 4.44M | 2.91M | 939k | 1.97M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (34%) | 3.77M | 2.27M | 730k | 1.54M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (25%) | 3.60M | 2.17M | 669k | 1.50M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (53%) | 9.13M | 3.65M | 905k | 2.74M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (8.36M). Best safe profit: Prison -3 (3.71M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (22%) | 8.36M | 4.14M | 713k | 3.42M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (27%) | 7.22M | 3.44M | 730k | 2.71M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (22%) | 7.09M | 4.31M | 604k | 3.71M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (24%) | 6.95M | 3.49M | 677k | 2.81M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (49%) | 9.34M | 3.73M | 892k | 2.84M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (55%) | 4.72M | 761k | 1.17M | -408k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -380k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (90%) | 7.63M | 4.67M | 1.45M | 3.22M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (113%) | 7.06M | 4.48M | 2.47M | 2.01M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (133%) | 6.97M | 3.71M | 3.68M | 35k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 132k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (119%) | 6.42M | 4.34M | 2.38M | 1.96M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (138%) | 6.00M | 4.78M | 3.38M | 1.39M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (86%) | 5.53M | 3.22M | 1.59M | 1.63M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (90%) | 4.93M | 2.50M | 2.27M | 228k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (108%) | 3.56M | 1.96M | 2.79M | -835k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -462k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (100%) | 2.50M | 1.58M | 1.30M | 278k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (8.56M). Best safe profit: Prison -3 (3.79M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (20%) | 8.56M | 4.24M | 708k | 3.53M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (25%) | 7.44M | 3.55M | 728k | 2.82M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (39%) | 7.28M | 4.32M | 790k | 3.53M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (22%) | 7.23M | 4.40M | 609k | 3.79M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (46%) | 9.51M | 3.80M | 886k | 2.91M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (51%) | 4.85M | 782k | 1.17M | -385k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (84%) | 7.82M | 4.78M | 1.41M | 3.37M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (106%) | 7.26M | 4.61M | 2.44M | 2.17M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (125%) | 7.24M | 3.86M | 3.66M | 197k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 269k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (122%) | 6.95M | 4.70M | 2.50M | 2.20M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (129%) | 6.21M | 4.94M | 3.35M | 1.59M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (81%) | 5.71M | 3.33M | 1.56M | 1.77M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (85%) | 5.10M | 2.58M | 2.24M | 347k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (101%) | 3.69M | 2.03M | 2.77M | -737k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -411k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (94%) | 2.61M | 1.65M | 1.28M | 362k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (9.05M). Best safe profit: True Asura (4.49M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (19%) | 9.05M | 4.48M | 720k | 3.76M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (38%) | 8.96M | 5.32M | 831k | 4.49M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (24%) | 7.84M | 3.74M | 739k | 3.00M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (19%) | 7.68M | 4.67M | 610k | 4.06M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (43%) | 9.95M | 3.97M | 897k | 3.08M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (79%) | 8.19M | 5.01M | 1.41M | 3.59M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (76%) | 5.94M | 3.46M | 1.56M | 1.91M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (80%) | 5.27M | 2.67M | 2.22M | 459k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (48%) | 5.03M | 811k | 1.17M | -362k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (100%) | 7.56M | 4.80M | 2.45M | 2.35M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (118%) | 7.50M | 4.00M | 3.65M | 353k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 402k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (115%) | 7.23M | 4.89M | 2.50M | 2.39M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (122%) | 6.45M | 5.13M | 3.35M | 1.78M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (96%) | 3.84M | 2.11M | 2.76M | -649k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -363k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (89%) | 2.72M | 1.72M | 1.27M | 445k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: True Asura (9.21M). Best safe profit: True Asura (4.63M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (36%) | 9.21M | 5.46M | 828k | 4.63M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (18%) | 9.16M | 4.54M | 715k | 3.82M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (22%) | 8.02M | 3.82M | 737k | 3.09M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (18%) | 7.82M | 4.76M | 607k | 4.15M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (41%) | 10.13M | 4.05M | 889k | 3.16M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (75%) | 8.42M | 5.14M | 1.40M | 3.75M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (72%) | 6.11M | 3.56M | 1.55M | 2.02M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (76%) | 5.45M | 2.76M | 2.21M | 556k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (46%) | 5.17M | 834k | 1.17M | -340k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (95%) | 7.77M | 4.93M | 2.43M | 2.50M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (112%) | 7.70M | 4.10M | 3.61M | 488k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 516k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (109%) | 7.45M | 5.04M | 2.49M | 2.55M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (115%) | 6.65M | 5.29M | 3.34M | 1.95M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (90%) | 3.96M | 2.18M | 2.76M | -576k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -326k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (84%) | 2.82M | 1.78M | 1.26M | 517k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Nagas (10.52M). Best safe profit: True Asura (4.70M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (38%) | 10.52M | 4.20M | 888k | 3.31M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (17%) | 9.43M | 4.67M | 711k | 3.96M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (34%) | 9.31M | 5.52M | 820k | 4.70M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (21%) | 8.22M | 3.92M | 732k | 3.19M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (17%) | 8.07M | 4.91M | 605k | 4.30M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (40%) | 2.81M | 453k | 779k | -327k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (71%) | 8.67M | 5.30M | 1.37M | 3.93M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (74%) | 6.58M | 3.84M | 1.58M | 2.25M | 4.3 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (72%) | 5.63M | 2.86M | 2.18M | 675k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (79%) | 2.91M | 1.84M | 1.23M | 604k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (105%) | 8.33M | 5.63M | 2.64M | 3.00M | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (90%) | 8.00M | 5.08M | 2.40M | 2.68M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (106%) | 7.94M | 4.23M | 3.58M | 653k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (109%) | 6.87M | 5.46M | 3.31M | 2.16M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (86%) | 4.09M | 2.25M | 2.73M | -474k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -274k/h |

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
