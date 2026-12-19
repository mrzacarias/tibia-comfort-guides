# King Aslan instanced hunts: paladin (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo paladin makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a paladin and calibrated on four tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical paladin handles safely: 50: 282k (Cyclop Edron); 100: 1.19M (Hero Fortress); 150: 1.85M (Hero Fortress); 200: 2.06M (Hero Fortress); 250: 2.37M (Were Lions); 300: 2.77M (Were Lions); 400: 4.46M (Winter Court); 500: 6.31M (Winter Court); 600: 6.77M (Winter Court); 800: 7.58M (Winter Court); 1000: 9.20M (Nagas).
- **Danger:** a paladin has about two-thirds of a knight's health. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested paladin hunted the Hero instance at about levels 201 to 227, where it shows as Safe (about 13%).
- **Positioning:** the numbers assume at most 4 monsters next to you (a half box against a wall holds 5, a corner box 3). Kiting (walking with the pull behind you) takes less damage than any box: use it where an instance shows as Hard.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Ethereal Barrage (`exori dir moe`, from level 60) > Divine Barrage (`exori dir san`, from 70).
  - Divine Caldera (`exevo mas san`, from 50, everything within 3 squares of you) in Divine Barrage's place on 2+ comes out about even in half boxes (tested at 294: 2.5% more raw XP in 5-minute hunts, within the noise). On 4+ with Divine Barrage below it, it lost 7% at 301.
  - Six or more: Divine Grenade (`exevo tempo mas san`) first, **from level 300 only**. King Aslan's spell list shows it at level 1, but the spell also needs a Wheel of Destiny Revelation stage (250 points in one quadrant, about level 300); without it, it doesn't cast. The tested paladin never cast it at levels 201 to 211.
  - One monster: Ethereal Spear (`exori con`).
  - Stance: Sharpshooter (`utori con`) on: 32% more distance fighting.
  - Healing: `exura` at 90% health, `exura gran` at 80%, `exura gran san` at 50%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. In the tested hunts this ladder used 37% fewer potions per kill than `exura san` at 90% and `exura gran san` at 70%, for the same healing: `exura` heals the most per mana.
  - Kiting with the pull spread out: Caldera only reaches what's next to you; Divine Barrage, cast on the target, reaches the pull.
- **Arrows:** one shot every 2 seconds, all hunt (1,800 an hour).
  - Below level 150: burst arrows. They're conjured (`exevo con flam`), so they cost no gold here. The Hunt Analyser still prices them (about 36k an hour), so its supplies show more than this guide.
  - From level 150: diamond arrows, 130 gold each at NPCs: 234k an hour in Supplies/h. They hit harder and hit 21 squares around the target instead of 9, so kills come faster and you take less damage per kill. In the Hero instance at 214 they give **about 19% more raw XP** (1.91M against 1.61M an hour) for **about 75k less profit an hour** (232k against 305k, at the tested hunts' loot, below the tables' 2×). The tested hunts agree: 1,659 and 2,057 kills an hour with diamond arrows against 1,385 with burst arrows, and a bit less profit at NPC prices (about 270k against 295k an hour, burst arrows free).
- **No imbuements in the numbers** (as the tested hunts). A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the guide splits each kill into fighting and walking + looting. On eight tested Hero hunts (levels about 201 to 330), the real fights were 1.87 times faster than the model's near level 220 and 2.36 times faster from 300 (a straight line between, flat outside: gear, Wheel and macros add damage the model doesn't track), and walking + looting takes 0.5 seconds a kill (area looting, a dense private instance; the model counts about 2.7). So instances with long fights (monsters with a lot of health) get a smaller boost than Hero's short ones. Hero hunts alone can't tell the two apart, so the 0.5 is the value that fits the five vocations' hunts best. Kills, XP, loot and supplies per hour follow, as far as the respawn allows; the eight hunts land within 11% of the guide. The model also spent more potions per kill than the hunts with the healing above: 242 gold against 139 with burst arrows, about 166 against 80 with diamond arrows at 214 to 225 and 138 against 77 at 301. So potions are cut to 57% below level 150 and to 52% from 150.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical paladin: distance fighting on the public guides' skill path (97 at 200, 107 at 600, 115 at 1000), magic level 30 at 200, then about one level per 50 (35 at 400, 45 at 1000), the public estimates' paladin gear, the Wheel of Destiny's health, a rift bow with burst arrows (diamond arrows from 150) and no imbuements (as the tested hunts). The tested paladin had distance 90 and magic level 23 at about 201, below this path. Spell damage uses Canary's formulas (King Aslan runs on Canary); the Barrages, too new for Canary, use their TibiaWiki base power the same way, which matched the tested paladin's damage meter (Ethereal Barrage about 44% of the damage, arrows 37%, Divine Barrage 17%). Divine Caldera (the comparison above) uses its TibiaWiki base power (150) the same way; Canary's own Caldera formula reads weaker than the tested hunts showed. No Wheel spell augments. Area spells hit the whole pull; burst arrows hit about half the other monsters around you, diamond arrows nearly all.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura gran san`) cast once a second; potions aren't counted, so they're extra margin. Where a third or more of the monsters paralyze you (asuras, furies and more), Danger takes the worst pull instead, one more monster joining it and no heal in between: paralyzed, you can't step back or out of the beams. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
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
- **Hero Fortress at levels 294 and 301** (distance 99, 104 with gear; magic level 26 to 27), December 9, diamond arrows, half boxes: at 294, Ethereal Barrage then Divine Barrage on 2+, 5.1 minutes, 2,338 kills and **2.62M raw XP an hour**; Ethereal Barrage then Divine Caldera on 2+, 5.1 minutes, 2,404 kills and **2.69M** (healing 501k against 448k an hour). At 301, both Barrages on 2+ (the macro above), 10.5 minutes: 426 kills (Hero 177, Vicious Squire 148, Renegade Knight 61, Vile Grandmaster 36, Lich 4) = 2,446 an hour, **2.74M raw XP an hour**, 422k supplies (about 234k of it diamond arrows) and 450k healing an hour, loot about 1.1M an hour at NPC prices; Caldera on 4+ with Divine Barrage on 2+ below it, 11.4 minutes: 2,295 kills and 2.56M raw XP an hour, 196 supplies a kill against 172. The model before calibration, at 301: 712 kills an hour and 138 gold of potions a kill (the hunt: 77); with Caldera in Divine Barrage's place, 714. The 301 hunt with both Barrages sets the level-300 point.
- For comparison, in the same instance a level 235 knight made 1,526 kills and 1.70M raw XP an hour (234k supplies), and a level 214 to 225 sorcerer about 1,700 kills and 1.9M raw XP an hour (81k supplies): the other guides.

## Levels 50–100

Best safe XP: Cyclop Edron (282k). Best safe profit: Cyclop Edron (65k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (35%) | 282k | 86k | 21k | 65k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (45%) | 425k | 305k | 23k | 282k | 3.5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (41%) | 170k | 0 | 36k | -36k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (481%) | 537k | 332k | 540k | -208k | 4.3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (91%) | 468k | 240k | 35k | 205k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (96%) | 245k | 129k | 112k | 17k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Hero Fortress (1.19M). Best safe profit: Stonerefiner (464k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (29%) | 1.19M | 628k | 201k | 428k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (23%) | 1.04M | 0 | 260k | -260k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -38k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (14%) | 793k | 570k | 109k | 460k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (12%) | 483k | 147k | 110k | 37k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (51%) | 930k | 477k | 138k | 339k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (225%) | 2.01M | 1.24M | 421k | 821k | 4.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (116%) | 194k | 103k | 497k | -394k | 1.8 | Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower |

## Levels 150–200

Best safe XP: Hero Fortress (1.85M). Best safe profit: Hero Fortress (587k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (18%) | 1.85M | 977k | 390k | 587k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (15%) | 1.42M | 0 | 427k | -427k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -266k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | 1.30M | 636k | 375k | 260k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (33%) | 1.19M | 608k | 336k | 272k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | 1.06M | 764k | 315k | 449k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (8%) | 653k | 199k | 314k | -115k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (71%) | 1.85M | 1.38M | 497k | 887k | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (109%) | 889k | 480k | 475k | 4k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (161%) | 208k | 63k | 750k | -687k | 2.7 | Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower |

## Levels 200–250

Best safe XP: Hero Fortress (2.06M). Best safe profit: Hero Fortress (701k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (14%) | 2.06M | 1.09M | 386k | 701k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (11%) | 1.86M | 0 | 452k | -452k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -266k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.39M | 678k | 362k | 316k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (25%) | 1.20M | 615k | 333k | 283k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (7%) | 1.04M | 747k | 312k | 435k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (6%) | 644k | 196k | 303k | -106k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (49%) | 2.07M | 1.55M | 490k | 1.06M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (78%) | 1.06M | 570k | 476k | 94k | 2.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (118%) | 342k | 103k | 748k | -645k | 2.7 | Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower |

## Levels 250–300

Best safe XP: Were Lions (2.37M). Best safe profit: Iksupan (1.42M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (38%) | 2.37M | 1.78M | 508k | 1.27M | 3.1 | Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (17%) | 2.35M | 1.83M | 408k | 1.42M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | 2.26M | 1.19M | 391k | 802k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (9%) | 1.68M | 0 | 426k | -426k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -269k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.54M | 750k | 364k | 386k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (39%) | 1.35M | 812k | 455k | 357k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (20%) | 1.32M | 676k | 341k | 335k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | 3.50M | 2.13M | 556k | 1.58M | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (68%) | 3.38M | 1.67M | 618k | 1.06M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (59%) | 3.09M | 1.29M | 509k | 780k | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (56%) | 2.56M | 1.27M | 589k | 680k | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (80%) | 1.68M | 1.07M | 439k | 635k | 1.7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (42%) | 1.03M | 348k | 436k | -88k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (60%) | 854k | 555k | 374k | 182k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (50%) | 758k | 364k | 434k | -70k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (165%) | 4.86M | 1.94M | 891k | 1.05M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (97%) | 1.97M | 998k | 730k | 268k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (94%) | 1.59M | 711k | 593k | 118k | 2.2 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (82%) | 895k | 423k | 641k | -218k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |

## Levels 300–350

Best safe XP: Were Lions (2.77M). Best safe profit: Iksupan (1.71M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (31%) | 2.77M | 2.08M | 539k | 1.54M | 3.1 | Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (14%) | 2.74M | 2.14M | 422k | 1.71M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 2.64M | 1.31M | 601k | 711k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (9%) | 2.61M | 1.37M | 407k | 967k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (8%) | 2.52M | 0 | 500k | -500k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -275k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (34%) | 2.33M | 1.40M | 582k | 813k | 2.2 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.80M | 793k | 350k | 442k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 1.29M | 434k | 467k | -32k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (75%) | 4.82M | 2.98M | 621k | 2.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (62%) | 4.22M | 2.57M | 596k | 1.97M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (56%) | 4.12M | 2.04M | 669k | 1.37M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (50%) | 3.66M | 1.53M | 541k | 985k | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (80%) | 2.40M | 1.21M | 796k | 417k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (79%) | 2.18M | 979k | 669k | 311k | 2.6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (67%) | 2.07M | 1.32M | 469k | 856k | 1.7 | Fury 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (60%) | 2.05M | 1.33M | 542k | 793k | 2.0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (68%) | 1.12M | 531k | 697k | -166k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (41%) | 949k | 455k | 463k | -8k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (137%) | 5.86M | 2.34M | 922k | 1.42M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

## Levels 350–400

Best safe XP: Asura Mirror (3.41M). Best safe profit: Were Lions (1.76M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.41M | 1.42M | 525k | 895k | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 3.30M | 1.64M | 633k | 1.01M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (37%) | 3.06M | 2.29M | 529k | 1.76M | 3.4 | Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (12%) | 2.77M | 2.16M | 416k | 1.74M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (7%) | 2.74M | 0 | 498k | -498k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -274k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (34%) | 2.69M | 1.61M | 604k | 1.01M | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (8%) | 2.65M | 1.40M | 402k | 998k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (11%) | 1.80M | 792k | 345k | 447k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (29%) | 1.39M | 470k | 468k | 2k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (35%) | 1.03M | 495k | 462k | 33k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (55%) | 5.55M | 2.75M | 706k | 2.04M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (63%) | 5.23M | 3.23M | 627k | 2.61M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (52%) | 4.47M | 2.72M | 594k | 2.12M | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (68%) | 2.56M | 1.30M | 795k | 501k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (67%) | 2.36M | 1.06M | 671k | 387k | 2.6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (51%) | 2.18M | 1.41M | 539k | 875k | 2.0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (58%) | 2.10M | 1.34M | 461k | 879k | 1.7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (58%) | 1.22M | 576k | 696k | -119k | 2.8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; takes only 41% of physical and holy damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (117%) | 6.21M | 2.48M | 902k | 1.58M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

## Levels 400–450

Best safe XP: Winter Court (4.46M). Best safe profit: Were Lions (1.94M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 4.46M | 2.21M | 661k | 1.55M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 4.09M | 1.70M | 538k | 1.17M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 4.07M | 2.48M | 565k | 1.91M | 3.3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 3.82M | 1.90M | 643k | 1.25M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 2.30M | 1.57M | 665k | 903k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (30%) | 1.98M | 1.19M | 580k | 614k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 1.16M | 697k | 476k | 220k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (55%) | 5.50M | 3.41M | 620k | 2.79M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (49%) | 4.46M | 2.24M | 650k | 1.59M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (70%) | 4.21M | 2.50M | 716k | 1.78M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (52%) | 4.19M | 2.00M | 682k | 1.31M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (71%) | 3.07M | 1.85M | 649k | 1.20M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (63%) | 2.82M | 1.74M | 705k | 1.03M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (49%) | 2.75M | 1.53M | 710k | 824k | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (48%) | 1.40M | 804k | 500k | 304k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (41%) | 931k | 610k | 474k | 136k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (83%) | 3.01M | 1.72M | 964k | 758k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Prison -3 (4.91M). Best safe profit: Prison -3 (2.39M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 4.91M | 2.99M | 592k | 2.39M | 4.0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 4.80M | 2.38M | 663k | 1.71M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 4.61M | 1.92M | 505k | 1.42M | 4.1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (33%) | 3.94M | 1.96M | 637k | 1.32M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 3.87M | 1.85M | 657k | 1.19M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (36%) | 3.57M | 1.79M | 599k | 1.19M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 2.42M | 1.65M | 665k | 983k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.22M | 1.34M | 580k | 759k | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 1.28M | 714k | 466k | 248k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 1.21M | 730k | 474k | 255k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (36%) | 988k | 647k | 475k | 172k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (48%) | 5.50M | 3.41M | 610k | 2.80M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | 4.43M | 2.63M | 717k | 1.91M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (63%) | 3.20M | 1.94M | 648k | 1.29M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (73%) | 3.17M | 1.81M | 944k | 866k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (55%) | 2.93M | 1.80M | 702k | 1.10M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (42%) | 1.48M | 850k | 500k | 350k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Winter Court (6.31M). Best safe profit: Prison -3 (2.65M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 6.31M | 3.12M | 695k | 2.43M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 5.33M | 3.24M | 592k | 2.65M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 5.10M | 2.13M | 499k | 1.63M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 4.89M | 3.02M | 594k | 2.43M | 4.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 4.86M | 2.44M | 645k | 1.79M | 4.8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (29%) | 4.13M | 2.05M | 637k | 1.41M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 4.06M | 1.93M | 656k | 1.28M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (37%) | 3.12M | 2.13M | 718k | 1.41M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 3.01M | 1.68M | 709k | 972k | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.41M | 1.45M | 587k | 867k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 1.57M | 901k | 501k | 401k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (32%) | 1.29M | 776k | 476k | 300k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (32%) | 1.04M | 680k | 475k | 205k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (55%) | 4.60M | 2.73M | 713k | 2.01M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (66%) | 4.06M | 2.45M | 645k | 1.81M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (65%) | 3.34M | 1.91M | 944k | 966k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (49%) | 3.10M | 1.91M | 705k | 1.20M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Winter Court (6.52M). Best safe profit: Were Hyenas (2.94M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 6.52M | 3.23M | 694k | 2.53M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (39%) | 5.72M | 3.54M | 600k | 2.94M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 5.57M | 3.39M | 591k | 2.80M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (37%) | 5.31M | 2.67M | 650k | 2.02M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.21M | 2.49M | 687k | 1.80M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (33%) | 5.14M | 2.14M | 496k | 1.65M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 3.60M | 2.01M | 744k | 1.26M | 2.8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 3.26M | 2.22M | 716k | 1.51M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 2.52M | 1.65M | 746k | 905k | 2.2 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 2.51M | 1.52M | 588k | 929k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 2.50M | 1.51M | 640k | 867k | 2.2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (34%) | 1.65M | 948k | 502k | 446k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 7.31M | 2.92M | 867k | 2.05M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | 4.78M | 2.84M | 711k | 2.13M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (60%) | 4.23M | 2.56M | 644k | 1.91M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 3.51M | 2.00M | 946k | 1.06M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (51%) | 3.44M | 2.12M | 690k | 1.43M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (6.77M). Best safe profit: Were Hyenas (3.03M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 6.77M | 3.35M | 691k | 2.66M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (35%) | 5.86M | 3.63M | 597k | 3.03M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (31%) | 5.77M | 3.51M | 589k | 2.92M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.47M | 2.61M | 679k | 1.93M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 5.44M | 2.73M | 644k | 2.08M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (31%) | 5.33M | 2.22M | 491k | 1.73M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 4.09M | 2.28M | 778k | 1.50M | 3.1 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 3.54M | 2.42M | 706k | 1.71M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 3.34M | 1.92M | 730k | 1.19M | 2.2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (40%) | 3.34M | 2.05M | 701k | 1.35M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 3.17M | 2.08M | 819k | 1.26M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 2.66M | 1.61M | 644k | 962k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 2.64M | 1.59M | 590k | 1.00M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (67%) | 7.49M | 2.99M | 859k | 2.13M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (45%) | 4.96M | 2.94M | 709k | 2.23M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (55%) | 4.40M | 2.66M | 644k | 2.02M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (54%) | 3.65M | 2.08M | 943k | 1.14M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (6.99M). Best safe profit: Were Hyenas (3.29M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 6.99M | 3.46M | 688k | 2.77M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (32%) | 6.27M | 3.88M | 594k | 3.29M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (28%) | 5.94M | 3.61M | 586k | 3.03M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (30%) | 5.68M | 2.85M | 644k | 2.21M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (34%) | 5.68M | 2.70M | 677k | 2.03M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (28%) | 5.52M | 2.30M | 491k | 1.81M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (36%) | 4.29M | 2.39M | 780k | 1.61M | 3.1 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (35%) | 3.72M | 2.54M | 707k | 1.83M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (37%) | 3.49M | 2.15M | 702k | 1.45M | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (36%) | 3.49M | 2.01M | 731k | 1.28M | 2.2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (36%) | 3.30M | 2.16M | 819k | 1.35M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 2.86M | 1.72M | 643k | 1.08M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (29%) | 2.74M | 1.66M | 591k | 1.07M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (61%) | 7.68M | 3.07M | 850k | 2.22M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (52%) | 5.70M | 3.38M | 742k | 2.64M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (51%) | 4.59M | 2.77M | 644k | 2.13M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (49%) | 3.82M | 2.18M | 944k | 1.24M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (7.21M). Best safe profit: Were Hyenas (3.35M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (26%) | 7.21M | 3.57M | 686k | 2.88M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (30%) | 6.36M | 3.93M | 588k | 3.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (26%) | 6.11M | 3.72M | 585k | 3.13M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (28%) | 5.85M | 2.93M | 644k | 2.29M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (32%) | 5.83M | 2.78M | 674k | 2.10M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (26%) | 5.62M | 2.34M | 489k | 1.85M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (38%) | 5.30M | 3.14M | 705k | 2.44M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (33%) | 4.38M | 2.44M | 777k | 1.67M | 3.1 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (39%) | 3.84M | 2.36M | 688k | 1.67M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (32%) | 3.80M | 2.59M | 705k | 1.89M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 3.65M | 2.39M | 847k | 1.55M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (33%) | 3.62M | 2.09M | 733k | 1.35M | 2.2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (40%) | 3.16M | 1.81M | 849k | 959k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (36%) | 2.95M | 1.78M | 643k | 1.14M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (27%) | 2.85M | 1.72M | 591k | 1.13M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | 2.69M | 1.62M | 526k | 1.10M | 2.8 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (57%) | 7.93M | 3.17M | 848k | 2.32M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (7.37M). Best safe profit: Were Hyenas (3.35M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (24%) | 7.37M | 3.65M | 680k | 2.97M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (27%) | 6.36M | 3.93M | 580k | 3.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (24%) | 6.30M | 3.83M | 583k | 3.25M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (29%) | 6.03M | 2.87M | 674k | 2.20M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (26%) | 6.00M | 3.01M | 639k | 2.37M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (24%) | 5.76M | 2.40M | 489k | 1.91M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (36%) | 5.48M | 3.25M | 705k | 2.54M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 5.01M | 2.88M | 827k | 2.06M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 4.77M | 2.66M | 769k | 1.89M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (40%) | 4.01M | 2.29M | 940k | 1.35M | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (38%) | 4.00M | 2.42M | 644k | 1.78M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (30%) | 3.95M | 2.70M | 704k | 1.99M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (36%) | 3.91M | 2.41M | 681k | 1.73M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (35%) | 3.79M | 2.48M | 848k | 1.64M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (34%) | 3.07M | 1.85M | 643k | 1.21M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (25%) | 2.94M | 1.77M | 590k | 1.18M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (53%) | 8.20M | 3.28M | 847k | 2.43M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (7.58M). Best safe profit: Prison -3 (3.39M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (22%) | 7.58M | 3.75M | 679k | 3.07M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (22%) | 6.53M | 3.97M | 582k | 3.39M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (25%) | 6.40M | 3.96M | 575k | 3.38M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (24%) | 6.24M | 3.13M | 639k | 2.49M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (49%) | 8.37M | 3.34M | 837k | 2.51M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (55%) | 3.72M | 600k | 980k | -380k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -346k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (90%) | 6.18M | 3.78M | 1.23M | 2.54M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (113%) | 5.73M | 3.64M | 2.05M | 1.58M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (133%) | 5.48M | 2.92M | 2.98M | -63k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 20k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (119%) | 5.07M | 3.43M | 1.95M | 1.47M | 3.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (138%) | 4.77M | 3.79M | 2.75M | 1.04M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (86%) | 4.40M | 2.56M | 1.33M | 1.23M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (90%) | 3.85M | 1.95M | 1.84M | 110k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (108%) | 2.76M | 1.52M | 2.26M | -741k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -418k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (100%) | 1.97M | 1.24M | 1.07M | 167k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (7.86M). Best safe profit: Prison -3 (3.48M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (20%) | 7.86M | 3.89M | 677k | 3.21M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (21%) | 6.66M | 4.06M | 578k | 3.48M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (25%) | 6.44M | 3.07M | 671k | 2.40M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (39%) | 6.41M | 3.80M | 732k | 3.07M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (46%) | 8.70M | 3.48M | 838k | 2.64M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (51%) | 3.87M | 624k | 984k | -360k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -335k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (84%) | 6.37M | 3.89M | 1.21M | 2.69M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (106%) | 5.90M | 3.75M | 2.03M | 1.72M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (125%) | 5.66M | 3.01M | 2.94M | 71k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 132k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (122%) | 5.51M | 3.73M | 2.06M | 1.67M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (129%) | 4.94M | 3.93M | 2.73M | 1.20M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (81%) | 4.55M | 2.65M | 1.31M | 1.34M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (85%) | 3.99M | 2.02M | 1.82M | 204k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (101%) | 2.85M | 1.57M | 2.23M | -658k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -377k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (94%) | 2.05M | 1.29M | 1.06M | 233k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (8.16M). Best safe profit: True Asura (3.85M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (19%) | 8.16M | 4.04M | 680k | 3.36M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (38%) | 7.76M | 4.61M | 759k | 3.85M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (20%) | 6.78M | 4.12M | 582k | 3.54M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (24%) | 6.59M | 3.14M | 667k | 2.47M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (43%) | 8.84M | 3.53M | 831k | 2.70M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (79%) | 6.55M | 4.00M | 1.19M | 2.81M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (76%) | 4.72M | 2.75M | 1.31M | 1.45M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (80%) | 4.11M | 2.09M | 1.80M | 288k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (48%) | 3.96M | 639k | 981k | -342k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (100%) | 6.07M | 3.86M | 2.01M | 1.84M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (118%) | 5.86M | 3.13M | 2.94M | 188k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 232k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (115%) | 5.69M | 3.84M | 2.04M | 1.81M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (122%) | 5.09M | 4.05M | 2.71M | 1.34M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (96%) | 2.95M | 1.63M | 2.21M | -588k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -340k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (89%) | 2.13M | 1.34M | 1.05M | 298k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (8.36M). Best safe profit: True Asura (3.99M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (18%) | 8.36M | 4.14M | 679k | 3.46M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (36%) | 8.01M | 4.75M | 759k | 3.99M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (18%) | 6.95M | 4.23M | 573k | 3.66M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (22%) | 6.79M | 3.24M | 668k | 2.57M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (41%) | 9.01M | 3.60M | 827k | 2.77M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (75%) | 6.73M | 4.12M | 1.18M | 2.93M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (72%) | 4.88M | 2.84M | 1.30M | 1.54M | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (76%) | 4.26M | 2.16M | 1.79M | 366k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (46%) | 4.08M | 658k | 982k | -324k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (95%) | 6.25M | 3.97M | 2.00M | 1.97M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (112%) | 6.03M | 3.21M | 2.92M | 297k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 323k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (109%) | 5.87M | 3.97M | 2.03M | 1.94M | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (115%) | 5.27M | 4.19M | 2.71M | 1.49M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (90%) | 3.06M | 1.68M | 2.22M | -532k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -311k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (84%) | 2.21M | 1.40M | 1.04M | 355k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Nagas (9.20M). Best safe profit: True Asura (4.10M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (38%) | 9.20M | 3.68M | 819k | 2.86M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (17%) | 8.48M | 4.20M | 673k | 3.53M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (34%) | 8.19M | 4.86M | 754k | 4.10M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (17%) | 7.20M | 4.38M | 572k | 3.81M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (21%) | 6.96M | 3.32M | 665k | 2.65M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (40%) | 2.21M | 356k | 659k | -303k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (71%) | 6.94M | 4.24M | 1.16M | 3.08M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (74%) | 5.25M | 3.06M | 1.33M | 1.73M | 4.3 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (72%) | 4.39M | 2.22M | 1.77M | 459k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (79%) | 2.29M | 1.44M | 1.02M | 422k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (105%) | 6.59M | 4.46M | 2.15M | 2.31M | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (90%) | 6.44M | 4.09M | 1.98M | 2.11M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (106%) | 6.23M | 3.32M | 2.89M | 427k | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (109%) | 5.42M | 4.31M | 2.67M | 1.64M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (86%) | 3.16M | 1.74M | 2.19M | -452k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -270k/h |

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
