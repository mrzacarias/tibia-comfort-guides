# King Aslan instanced hunts: monk (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo monk makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a monk and calibrated on tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical monk handles safely: 50: 464k (Ravenous Lava Lurker); 100: 1.86M (Ravenous Lava Lurker); 150: 1.92M (Hero Fortress); 200: 2.18M (Ravenous Lava Lurker); 250: 2.18M (Hero Fortress); 300: 2.60M (Were Lions); 400: 4.20M (Asura Mirror); 500: 5.37M (Winter Court); 600: 6.12M (Winter Court); 800: 6.78M (Winter Court); 1000: 7.87M (True Asura).
- **Danger:** a monk has about two-thirds of a knight's health and fights up close. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested monk hunted the Hero instance at about levels 206 to 217, where it shows as Safe (about 16% at 200).
- **The weapon's elemental bond decides a lot.** A monk weapon turns your damage into its bond's element. In the tested Hero hunts an earth-bond weapon (sai of enlightenment) killed a third slower than a physical one (pair of iron fists, 8.9k at NPCs), because Heroes take 50% earth and 90% physical. The numbers use a physical bond; the Notes say when an instance's monsters take clearly more earth or energy, and that bond fits better there.
- **The macro the numbers use** (King Aslan's macro helper, 5 attack slots):
  1. Spiritual Outburst (`exori gran mas nia`) on 1+ (from level 300, a Wheel of Destiny spell), first.
  2. Sweeping Takedown (`exori mas nia`) on 1+ (from 60).
  3. Greater Flurry of Blows (`exori gran mas pug`) on 1+ (from 90).
  4. Chained Penance (`exori med pug`) on 1+ (from 70).
  5. Thousand Fist Blows (`exori mas amp pug`) on 1+ (from 120). Below 120, Flurry of Blows (`exori mas pug`) on 1+ takes its slot; below 70, Double Jab (`exori pug`) on 1+ and Greater Tiger Clash (`exori nia`) on 2+ take the free slots.
  - Stance: Virtue of Harmony (`utori virtu`): every spender leaves 1 harmony behind, so the next one comes sooner.
  - Healing: `exura` at 95% health, `exura gran` at 85%, `exura gran tio` at 65%; great mana potion at 60% mana, strong health potion at 50% health. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Why the spenders go first:** spenders spend all your harmony (up to 5 points, more damage per point) and cut your builders' cooldowns by 2 seconds per point, so they should never wait behind a builder. This order and stance come from a 2026 monk guide video; the tested monk at 293 killed 2,230 an hour with it (2.50M raw XP), about 15% over the old macro's estimate for that level.
- **No imbuements in the numbers** (as the tested hunts). A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.5 times slower than the tested monk with the physical weapon at level ~213 to 217 (fist 88, the old macro) and 3.1 times slower at 293 (fist 95, the macro above), with the macro casting every 2 seconds, area looting, a dense private instance. The guide uses the average of the two, 2.75: kills, XP, loot and supplies per hour are 2.75 times the model's, as far as the respawn allows, so the numbers read a bit high near 215 and low near 300; supplies per kill are cut to 82%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical monk: fist fighting on the public guides' skill path, magic level like a paladin's, the public estimates' monk gear, the Wheel of Destiny's health, the best fist weapon an NPC sells below level 80 and a pair of iron fists (attack 38, physical bond) from 80, no imbuements. Spell damage uses Canary's monk formulas (King Aslan runs on Canary): base power x fist fighting x weapon attack plus level / 5, harmony as Canary counts it, and Thousand Fist Blows (not in Canary) from its TibiaWiki base power. Each harmony point gained or spent heals you a little; the numbers count it.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura gran tio`) cast once a second; potions aren't counted, so they're extra margin. Where a third or more of the monsters paralyze you (asuras, furies and more), Danger takes the worst pull instead, one more monster joining it and no heal in between: paralyzed, you can't step back or out of the beams. It's a share of your health (half boxes, as the tested hunts: melee in full from at most 5 monsters). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical monk has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup) and keeps the level 80 weapon, so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance) with sai of enlightenment (earth bond), level 206, fist 88, 19.5 minutes, December 2026: 330 kills (Hero 137, Vicious Squire 112, Renegade Knight 48, Vile Grandmaster 30, Lich 3) = 1,016 an hour, **1.14M raw XP an hour** (the kills times TibiaWiki's experience), 252k supplies and 612k healing an hour; the loot was worth about 633k an hour at NPC prices. The tested macro: Greater Flurry of Blows, Flurry of Blows and Thousand Fist Blows on 3+, Sweeping Takedown on 4+, Chained Penance on 1+; healing `exura gran` 85%, `exura gran tio` 70%; Virtue of Justice; half boxes, no imbuements.
- **Hero Fortress again**, the same monk and sai right after, level ~210 to 213, 16.2 minutes: 315 kills = 1,165 an hour, **1.31M raw XP an hour**, 256k supplies and 594k healing an hour; loot about 651k an hour at NPC prices.
- **Hero Fortress with a pair of iron fists** (physical bond, attack 38), the same monk right after, level ~213 to 217, 15.8 minutes: 433 kills (Hero 180, Vicious Squire 153, Renegade Knight 60, Vile Grandmaster 36, Lich 4) = 1,648 an hour, **1.84M raw XP an hour** (exactly the kills times TibiaWiki's experience), 235k supplies (143 a kill against 234 with the sai) and 515k healing an hour; loot about 775k an hour at NPC prices. The model before calibration, at 215: 668 kills an hour and 163 gold of potions a kill. This hunt sets the level-215 point of the pace and the supplies; the sai hunts check them (supplies a kill match; the model reads the earth bond a little milder than the hunts did).
- **Hero Fortress at level 293** (fist 95), December 9, 12.9 minutes, with the macro above (Spiritual Outburst not cast yet: it needs 300) and Virtue of Harmony: 480 kills (Hero 199, Vicious Squire 164, Renegade Knight 69, Vile Grandmaster 43, Lich 5) = 2,230 an hour, **2.50M raw XP an hour**, 282k supplies (126 a kill) and 454k healing an hour; loot about 830k an hour at NPC prices. The model before calibration, at 293: 727 kills an hour and 164 gold of potions a kill. This hunt sets the level-300 point.
- For comparison, in the same instance: a level 235 knight 1.70M raw XP an hour (1.96M with Blood Rage), a level 214 to 225 sorcerer about 1.9M, a level 211 to 227 paladin with diamond arrows about 1.98M (the other guides).

## Levels 50–100

Best safe XP: Ravenous Lava Lurker (464k). Best safe profit: Cyclop Edron (-9k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (40%) | 464k | 0 | 369k | -369k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (38%) | 243k | 74k | 84k | -10k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (50%) | 464k | 333k | 143k | 190k | 3.5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (503%) | 930k | 576k | 1.54M | -964k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -903k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (93%) | 489k | 258k | 535k | -277k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (89%) | 426k | 218k | 238k | -20k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.86M). Best safe profit: Hero Fortress (451k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (22%) | 1.86M | 0 | 643k | -643k | 2.0 | **more than one potion a second: not huntable like this**; Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -85k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (35%) | 1.58M | 834k | 383k | 451k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (15%) | 751k | 539k | 131k | 408k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (13%) | 340k | 104k | 95k | 8k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (56%) | 719k | 368k | 155k | 213k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (72%) | 10k | 5k | 1.17M | -1.17M | 1.1 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes 15% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (244%) | 2.68M | 1.66M | 1.17M | 490k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

## Levels 150–200

Best safe XP: Hero Fortress (1.92M). Best safe profit: Hero Fortress (662k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (25%) | 1.92M | 1.01M | 352k | 659k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (15%) | 1.91M | 0 | 520k | -520k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -37k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (24%) | 1.32M | 644k | 280k | 364k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | 816k | 586k | 149k | 437k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (37%) | 797k | 408k | 150k | 259k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (9%) | 386k | 118k | 98k | 20k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (85%) | 2.25M | 1.69M | 735k | 953k | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (132%) | 1.54M | 833k | 1.23M | -401k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better; most profit one group at a time: -380k/h |

No numbers here: Burster Spectre.

## Levels 200–250

Best safe XP: Ravenous Lava Lurker (2.18M). Best safe profit: Hero Fortress (811k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (11%) | 2.18M | 0 | 474k | -474k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (16%) | 2.12M | 1.12M | 307k | 811k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.45M | 708k | 249k | 459k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (27%) | 894k | 458k | 155k | 303k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (8%) | 892k | 641k | 163k | 478k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (6%) | 435k | 133k | 103k | 30k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (60%) | 2.54M | 1.90M | 645k | 1.25M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (93%) | 1.78M | 960k | 1.10M | -138k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |

No numbers here: Burster Spectre.

## Levels 250–300

Best safe XP: Hero Fortress (2.18M). Best safe profit: Iksupan (1.28M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | 2.18M | 1.15M | 280k | 868k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (19%) | 2.07M | 1.61M | 331k | 1.28M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.47M | 718k | 225k | 493k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (22%) | 899k | 460k | 151k | 309k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (66%) | 3.64M | 1.81M | 968k | 838k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (61%) | 3.32M | 1.38M | 572k | 809k | 2.4 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (59%) | 2.62M | 1.57M | 864k | 703k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (47%) | 2.60M | 1.94M | 583k | 1.36M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (49%) | 2.27M | 765k | 861k | -97k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (74%) | 1.87M | 1.01M | 1.01M | -2k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (62%) | 1.84M | 1.19M | 618k | 577k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (57%) | 1.72M | 826k | 879k | -53k | 1.2 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (179%) | 4.99M | 1.99M | 2.86M | -869k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -732k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (83%) | 4.53M | 2.24M | 1.27M | 968k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (81%) | 3.76M | 2.29M | 1.18M | 1.11M | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (83%) | 2.50M | 1.59M | 580k | 1.01M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (106%) | 2.21M | 1.12M | 1.93M | -816k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -564k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (99%) | 1.80M | 805k | 1.03M | -223k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (88%) | 316k | 158k | 1.46M | -1.30M | 2.7 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; takes 35% of physical damage but 96% of earth: an earth-bond weapon fits better |

## Levels 300–350

Best safe XP: Were Lions (2.60M). Best safe profit: Were Lions (1.35M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (39%) | 2.60M | 1.94M | 591k | 1.35M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | 2.18M | 1.15M | 295k | 856k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (15%) | 2.07M | 1.61M | 351k | 1.26M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (11%) | 1.47M | 718k | 249k | 470k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (18%) | 899k | 460k | 168k | 292k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (69%) | 4.54M | 2.25M | 1.25M | 1.00M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | 3.96M | 2.41M | 1.29M | 1.12M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.21M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (53%) | 3.76M | 1.57M | 609k | 959k | 2.9 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (55%) | 3.64M | 1.81M | 948k | 857k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (49%) | 2.61M | 1.56M | 879k | 686k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (57%) | 2.56M | 1.23M | 1.14M | 81k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (69%) | 2.50M | 1.59M | 594k | 999k | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (41%) | 2.27M | 765k | 882k | -117k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 1.86M | 1.00M | 991k | 11k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (52%) | 1.82M | 1.18M | 646k | 535k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (73%) | 304k | 150k | 1.46M | -1.31M | 2.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (149%) | 5.00M | 2.00M | 2.80M | -804k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -677k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (88%) | 2.21M | 1.12M | 1.92M | -804k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -547k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (82%) | 1.82M | 818k | 1.03M | -208k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

Best safe XP: Summer Court (3.20M). Best safe profit: Were Lions (1.46M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 3.20M | 1.59M | 812k | 776k | 2.3 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 2.82M | 1.17M | 521k | 653k | 1.8 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (33%) | 2.68M | 2.01M | 552k | 1.46M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (35%) | 2.57M | 1.54M | 789k | 750k | 2.2 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 2.39M | 807k | 840k | -34k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (9%) | 2.22M | 1.17M | 284k | 885k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (13%) | 2.10M | 1.63M | 338k | 1.30M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (40%) | 1.83M | 879k | 863k | 16k | 1.2 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (9%) | 1.47M | 718k | 249k | 470k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (58%) | 4.80M | 2.38M | 1.16M | 1.21M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (63%) | 4.12M | 2.51M | 1.18M | 1.33M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.41M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (73%) | 3.94M | 2.44M | 802k | 1.63M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (79%) | 2.85M | 1.28M | 1.41M | -132k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit with pulls of up to 2: -67k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (59%) | 2.50M | 1.59M | 553k | 1.04M | 1.7 | Fury 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (55%) | 2.42M | 1.58M | 690k | 885k | 2.0 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (75%) | 2.30M | 1.17M | 1.81M | -649k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -432k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (52%) | 1.97M | 1.06M | 915k | 146k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (62%) | 333k | 166k | 1.91M | -1.74M | 2.4 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.55M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (128%) | 5.22M | 2.08M | 2.69M | -608k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -506k/h |

## Levels 400–450

Best safe XP: Asura Mirror (4.20M). Best safe profit: Were Lions (1.68M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.20M | 1.75M | 562k | 1.19M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 4.01M | 1.99M | 851k | 1.14M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 3.02M | 1.82M | 893k | 927k | 1.9 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 1.82M | 1.24M | 821k | 423k | 1.6 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (51%) | 4.98M | 2.46M | 1.09M | 1.37M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (77%) | 4.64M | 2.75M | 1.29M | 1.46M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (58%) | 4.39M | 2.67M | 1.25M | 1.43M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.61M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (62%) | 4.33M | 2.06M | 1.14M | 918k | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (59%) | 4.32M | 2.17M | 1.14M | 1.03M | 4.3 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (63%) | 4.24M | 2.63M | 785k | 1.84M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (76%) | 3.63M | 2.20M | 1.13M | 1.07M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (70%) | 3.28M | 2.02M | 1.41M | 613k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (57%) | 3.01M | 1.68M | 1.13M | 549k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (54%) | 2.55M | 1.47M | 969k | 498k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (46%) | 2.10M | 1.26M | 886k | 377k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (48%) | 1.63M | 1.07M | 888k | 182k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (94%) | 3.16M | 1.81M | 2.42M | -613k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 2: -541k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Summer Court (4.41M). Best safe profit: Were Lions (1.77M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 4.41M | 2.19M | 837k | 1.35M | 3.2 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 4.28M | 1.78M | 529k | 1.25M | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (33%) | 3.16M | 1.91M | 863k | 1.05M | 1.9 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 2.63M | 1.80M | 955k | 842k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (52%) | 5.66M | 2.80M | 1.24M | 1.56M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (68%) | 4.83M | 2.86M | 1.21M | 1.65M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (53%) | 4.59M | 2.31M | 1.14M | 1.17M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.19M/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (51%) | 4.55M | 2.77M | 1.15M | 1.62M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.79M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 4.46M | 2.13M | 1.06M | 1.07M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | 4.34M | 2.69M | 731k | 1.96M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (68%) | 3.77M | 2.28M | 1.04M | 1.23M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (62%) | 3.38M | 2.08M | 1.31M | 766k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (50%) | 3.14M | 1.75M | 1.05M | 701k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (48%) | 2.63M | 1.52M | 917k | 600k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (41%) | 2.17M | 1.31M | 849k | 458k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (42%) | 1.72M | 1.13M | 858k | 271k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (83%) | 3.31M | 1.89M | 2.33M | -445k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -240k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Winter Court (5.37M). Best safe profit: Were Lions (1.83M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.37M | 2.66M | 924k | 1.73M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.79M | 2.00M | 521k | 1.47M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.71M | 2.34M | 813k | 1.53M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 4.43M | 2.70M | 881k | 1.82M | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 4.00M | 2.01M | 832k | 1.17M | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 3.47M | 2.10M | 835k | 1.26M | 2.1 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 2.72M | 1.86M | 913k | 945k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (36%) | 2.27M | 1.37M | 821k | 549k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 2.25M | 1.25M | 786k | 467k | 1.4 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 1.76M | 1.15M | 818k | 336k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (61%) | 4.99M | 2.96M | 1.13M | 1.84M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (49%) | 4.62M | 2.20M | 974k | 1.23M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 4.39M | 2.72M | 683k | 2.03M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (61%) | 3.91M | 2.36M | 964k | 1.40M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (78%) | 3.55M | 2.03M | 2.38M | -351k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -116k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (56%) | 3.49M | 2.15M | 1.23M | 921k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (43%) | 2.80M | 1.61M | 891k | 720k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Winter Court (5.57M). Best safe profit: Prison -3 (2.07M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 5.57M | 2.76M | 864k | 1.89M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 4.88M | 2.03M | 489k | 1.54M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 4.84M | 2.95M | 909k | 2.04M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.07M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (33%) | 4.81M | 2.39M | 767k | 1.62M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 4.40M | 2.10M | 867k | 1.23M | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (34%) | 4.14M | 2.08M | 798k | 1.28M | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 3.68M | 2.22M | 800k | 1.42M | 2.3 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.41M | 2.33M | 997k | 1.33M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 2.90M | 1.67M | 859k | 808k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (33%) | 2.35M | 1.42M | 793k | 623k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (36%) | 2.34M | 1.31M | 761k | 547k | 1.4 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 1.86M | 1.22M | 797k | 424k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (80%) | 6.07M | 2.43M | 2.34M | 86k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 4: 165k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (55%) | 5.13M | 3.05M | 1.04M | 2.01M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (56%) | 4.04M | 2.44M | 910k | 1.53M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (71%) | 3.71M | 2.12M | 2.31M | -184k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 5k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (50%) | 3.63M | 2.23M | 1.15M | 1.08M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (6.12M). Best safe profit: Were Hyenas (2.25M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (38%) | 6.12M | 3.03M | 946k | 2.08M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (39%) | 5.04M | 2.53M | 882k | 1.65M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (34%) | 4.97M | 2.07M | 464k | 1.61M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 4.95M | 3.01M | 909k | 2.10M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.17M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (30%) | 4.94M | 2.45M | 731k | 1.72M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 4.90M | 2.34M | 882k | 1.45M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 3.91M | 2.36M | 781k | 1.58M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.53M | 2.41M | 943k | 1.47M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 3.46M | 1.93M | 905k | 1.02M | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (38%) | 3.25M | 1.96M | 900k | 1.06M | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 3.00M | 1.73M | 831k | 898k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (31%) | 1.91M | 1.25M | 766k | 486k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 6.17M | 2.46M | 2.14M | 328k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | 5.29M | 3.14M | 955k | 2.18M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (61%) | 4.67M | 2.82M | 1.07M | 1.76M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (65%) | 3.83M | 2.19M | 2.21M | -17k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 125k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (46%) | 3.72M | 2.29M | 1.06M | 1.23M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (6.31M). Best safe profit: Were Hyenas (2.32M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (35%) | 6.31M | 3.12M | 877k | 2.25M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 5.26M | 2.64M | 870k | 1.77M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (28%) | 5.17M | 2.57M | 705k | 1.86M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 5.12M | 3.12M | 870k | 2.25M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.30M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.08M | 2.42M | 850k | 1.57M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (31%) | 5.07M | 2.11M | 437k | 1.68M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 4.09M | 2.28M | 942k | 1.34M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 4.06M | 2.45M | 757k | 1.70M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 3.65M | 2.49M | 907k | 1.59M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 3.61M | 2.17M | 879k | 1.29M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (32%) | 3.11M | 1.79M | 805k | 986k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 2.91M | 1.90M | 947k | 956k | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (39%) | 2.85M | 1.76M | 760k | 996k | 2.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (68%) | 6.40M | 2.56M | 2.14M | 419k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 494k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (46%) | 5.44M | 3.23M | 889k | 2.34M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (56%) | 4.82M | 2.91M | 988k | 1.93M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 3.99M | 2.28M | 2.13M | 149k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 246k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (6.45M). Best safe profit: Prison -3 (2.41M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (32%) | 6.45M | 3.19M | 838k | 2.36M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 5.44M | 2.59M | 867k | 1.73M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 5.41M | 2.71M | 838k | 1.88M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (38%) | 5.35M | 1.80M | 862k | 943k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | 5.27M | 3.21M | 839k | 2.37M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.41M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (29%) | 5.21M | 2.17M | 418k | 1.75M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 4.50M | 2.51M | 978k | 1.53M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 4.45M | 2.56M | 997k | 1.57M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 4.19M | 2.53M | 735k | 1.79M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (39%) | 3.93M | 2.42M | 905k | 1.51M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.84M | 2.62M | 920k | 1.70M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 3.77M | 2.27M | 857k | 1.41M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 3.58M | 2.34M | 1.10M | 1.25M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (63%) | 6.57M | 2.62M | 2.05M | 570k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 643k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (43%) | 5.61M | 3.33M | 859k | 2.47M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (52%) | 4.97M | 3.00M | 919k | 2.08M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (55%) | 4.12M | 2.36M | 2.05M | 302k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 371k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (6.63M). Best safe profit: True Asura (2.56M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 6.63M | 3.28M | 802k | 2.48M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 5.71M | 3.39M | 822k | 2.56M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 5.56M | 2.65M | 831k | 1.82M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 5.53M | 2.78M | 801k | 1.98M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 5.48M | 1.85M | 829k | 1.02M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (29%) | 5.39M | 3.28M | 803k | 2.48M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.53M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (23%) | 5.34M | 2.65M | 643k | 2.01M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 4.61M | 2.65M | 966k | 1.69M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (35%) | 4.59M | 2.56M | 909k | 1.65M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (30%) | 4.33M | 2.62M | 715k | 1.90M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (36%) | 4.08M | 2.51M | 863k | 1.65M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.92M | 2.67M | 882k | 1.79M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | 3.88M | 2.34M | 830k | 1.51M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 3.86M | 2.53M | 1.15M | 1.38M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | 3.62M | 2.19M | 684k | 1.50M | 2.8 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (58%) | 6.67M | 2.66M | 1.86M | 804k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (51%) | 4.27M | 2.44M | 1.97M | 468k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 535k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (6.78M). Best safe profit: True Asura (2.70M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 6.78M | 3.35M | 764k | 2.59M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (37%) | 5.89M | 3.50M | 794k | 2.70M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (33%) | 5.72M | 2.73M | 803k | 1.92M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (30%) | 5.69M | 2.86M | 770k | 2.09M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (54%) | 6.87M | 2.74M | 1.85M | 892k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 964k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (59%) | 4.47M | 721k | 1.76M | -1.04M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -527k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (96%) | 6.43M | 3.93M | 2.85M | 1.08M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.13M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (116%) | 5.93M | 3.77M | 4.33M | -561k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -332k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (136%) | 5.80M | 3.92M | 4.61M | -695k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -247k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (138%) | 5.69M | 3.03M | 5.68M | -2.65M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.23M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (140%) | 5.41M | 4.30M | 5.50M | -1.20M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -489k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (99%) | 4.89M | 2.85M | 3.35M | -498k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -211k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (96%) | 4.46M | 2.26M | 3.64M | -1.38M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -638k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (105%) | 3.32M | 2.09M | 2.59M | -493k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (115%) | 2.81M | 1.55M | 4.77M | -3.22M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.91M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (6.91M). Best safe profit: True Asura (2.80M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (26%) | 6.91M | 3.42M | 732k | 2.69M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (35%) | 6.01M | 3.56M | 763k | 2.80M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 6.00M | 3.46M | 1.22M | 2.23M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (31%) | 5.82M | 2.77M | 760k | 2.01M | 4.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (51%) | 6.92M | 2.77M | 1.65M | 1.11M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (55%) | 4.57M | 737k | 1.67M | -932k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -484k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (91%) | 6.62M | 4.05M | 2.77M | 1.28M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.31M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (109%) | 6.09M | 3.87M | 4.23M | -366k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -184k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (128%) | 5.98M | 4.04M | 4.54M | -496k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -68k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (130%) | 5.88M | 3.13M | 5.61M | -2.48M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.11M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (132%) | 5.59M | 4.44M | 5.43M | -990k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -342k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (93%) | 5.03M | 2.93M | 3.27M | -337k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -79k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (91%) | 4.58M | 2.32M | 3.54M | -1.22M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -518k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (99%) | 3.42M | 2.16M | 2.51M | -352k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (108%) | 2.90M | 1.60M | 4.69M | -3.09M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.82M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (7.25M). Best safe profit: True Asura (3.03M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (24%) | 7.25M | 3.59M | 733k | 2.85M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (33%) | 6.40M | 3.79M | 764k | 3.03M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 6.30M | 3.63M | 1.20M | 2.43M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (29%) | 6.23M | 2.97M | 769k | 2.20M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (48%) | 7.43M | 2.97M | 1.73M | 1.24M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.31M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (52%) | 4.77M | 769k | 1.61M | -841k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -444k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (85%) | 6.92M | 4.23M | 2.73M | 1.50M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.53M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (103%) | 6.37M | 4.05M | 4.20M | -153k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -21k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (120%) | 6.23M | 4.21M | 4.49M | -280k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 126k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (122%) | 6.14M | 3.27M | 5.60M | -2.33M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -993k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (124%) | 5.83M | 4.64M | 5.39M | -746k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -179k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (88%) | 5.24M | 3.05M | 3.23M | -178k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 53k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (85%) | 4.77M | 2.42M | 3.50M | -1.08M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -404k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (93%) | 3.55M | 2.24M | 2.45M | -214k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (102%) | 3.01M | 1.66M | 4.63M | -2.98M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.72M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (7.53M). Best safe profit: True Asura (3.37M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (23%) | 7.53M | 3.73M | 713k | 3.01M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 7.01M | 4.16M | 786k | 3.37M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 6.44M | 3.71M | 1.12M | 2.58M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (27%) | 6.36M | 3.03M | 734k | 2.30M | 4.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (45%) | 7.58M | 3.03M | 1.64M | 1.39M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.46M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (49%) | 4.92M | 793k | 1.55M | -761k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -408k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (81%) | 7.10M | 4.34M | 2.66M | 1.68M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.71M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (97%) | 6.55M | 4.16M | 4.12M | 36k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 120k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (114%) | 6.41M | 4.33M | 4.42M | -84k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 299k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (116%) | 6.29M | 3.35M | 5.49M | -2.14M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -873k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (118%) | 5.99M | 4.76M | 5.30M | -532k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -39k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (83%) | 5.40M | 3.15M | 3.17M | -25k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 176k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (81%) | 4.91M | 2.49M | 3.43M | -936k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -293k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (88%) | 3.65M | 2.30M | 2.38M | -79k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (96%) | 3.10M | 1.71M | 4.56M | -2.85M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.63M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: True Asura (7.87M). Best safe profit: True Asura (3.83M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 7.87M | 4.67M | 835k | 3.83M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (22%) | 7.59M | 3.76M | 682k | 3.08M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (33%) | 6.63M | 3.82M | 1.06M | 2.76M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (26%) | 6.54M | 3.11M | 726k | 2.39M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (43%) | 7.73M | 3.09M | 1.54M | 1.54M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.61M/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (77%) | 7.27M | 4.45M | 2.57M | 1.87M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (79%) | 5.54M | 3.23M | 3.10M | 137k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 309k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (77%) | 5.05M | 2.56M | 3.34M | -780k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -171k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (47%) | 5.04M | 814k | 1.47M | -660k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -370k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (92%) | 6.70M | 4.25M | 4.02M | 233k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 2: 277k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (108%) | 6.60M | 4.46M | 4.35M | 116k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 479k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (110%) | 6.47M | 3.45M | 5.40M | -1.95M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -741k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (112%) | 6.17M | 4.91M | 5.22M | -316k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: 108k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (83%) | 3.78M | 2.38M | 2.33M | 59k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (91%) | 3.20M | 1.76M | 4.49M | -2.73M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.52M/h |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Gazer Spectre** (from level 50): no numbers below level 100: below it the typical monk can't kill its monsters: they take 15% of physical damage.
- **Burster Spectre** (from level 150): the typical monk can't kill its monsters: they take 0% of physical damage.
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, monk weapons and spells (harmony, serene, virtues).
- Canary (open-source server): spawns, monster attacks and resistances, monk spell formulas, harmony and serene rules.
- tibiamaps.io for the links.
