# King Aslan instanced hunts: monk (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo monk makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a monk and calibrated on tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical monk handles safely: 50: 369k (Ravenous Lava Lurker); 100: 1.65M (Ravenous Lava Lurker); 150: 1.82M (Hero Fortress); 200: 1.92M (Hero Fortress); 250: 2.21M (Iksupan); 300: 3.16M (Were Lions); 400: 4.83M (Asura Mirror); 500: 6.05M (Winter Court); 600: 6.83M (Winter Court); 800: 7.49M (Winter Court); 1000: 8.62M (True Asura).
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
- **Calibrated on real hunts:** the guide splits each kill into fighting and walking + looting. On three tested hunts with the physical weapon (the Hero instance at about 215 and 293, Asura Mirror at 345), the real fights were 2.1 times faster than the model's near level 220 and 3.35 times faster from 300 (a straight line between, flat outside: gear, Wheel and macros add damage the model doesn't track), and walking + looting took 0.9 seconds a kill (area looting, a dense private instance; the model counts about 2.7). So instances with long fights (monsters with a lot of health) get a smaller boost than Hero's short ones. Kills, XP, loot and supplies per hour follow, as far as the respawn allows; the three hunts land within 1% of the guide. Supplies per kill are cut to 82%.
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

Best safe XP: Ravenous Lava Lurker (369k). Best safe profit: Cyclop Edron (-11k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (40%) | 369k | 0 | 293k | -293k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (38%) | 305k | 93k | 106k | -13k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (50%) | 515k | 370k | 159k | 211k | 3.5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (503%) | 749k | 463k | 1.24M | -775k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -724k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (89%) | 447k | 229k | 250k | -21k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (93%) | 400k | 211k | 438k | -227k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.65M). Best safe profit: Stonerefiner (533k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (22%) | 1.65M | 0 | 572k | -572k | 2.0 | **more than one potion a second: not huntable like this**; Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -66k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (35%) | 1.48M | 780k | 358k | 422k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (15%) | 980k | 704k | 171k | 533k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (13%) | 489k | 149k | 137k | 12k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (56%) | 924k | 473k | 199k | 274k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (72%) | 7k | 4k | 891k | -887k | 1.1 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes 15% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (244%) | 2.31M | 1.43M | 1.01M | 423k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

## Levels 150–200

Best safe XP: Hero Fortress (1.82M). Best safe profit: Hero Fortress (628k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (25%) | 1.82M | 960k | 334k | 626k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (15%) | 1.65M | 0 | 449k | -449k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -29k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (24%) | 1.41M | 687k | 299k | 388k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | 1.00M | 719k | 183k | 536k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (37%) | 945k | 484k | 177k | 307k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (9%) | 528k | 161k | 133k | 28k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (85%) | 2.04M | 1.53M | 665k | 862k | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (132%) | 1.24M | 671k | 994k | -323k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better; most profit one group at a time: -300k/h |

No numbers here: Burster Spectre.

## Levels 200–250

Best safe XP: Hero Fortress (1.92M). Best safe profit: Hero Fortress (735k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (16%) | 1.92M | 1.01M | 278k | 735k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (11%) | 1.85M | 0 | 402k | -402k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | 1.47M | 716k | 252k | 464k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (8%) | 981k | 705k | 180k | 525k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (27%) | 967k | 495k | 168k | 327k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (6%) | 518k | 158k | 123k | 35k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (60%) | 2.21M | 1.66M | 562k | 1.09M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (93%) | 1.43M | 769k | 880k | -111k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |

No numbers here: Burster Spectre.

## Levels 250–300

Best safe XP: Iksupan (2.21M). Best safe profit: Iksupan (1.37M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (19%) | 2.21M | 1.73M | 355k | 1.37M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | 2.21M | 1.16M | 284k | 879k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.57M | 766k | 240k | 526k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (6%) | 1.08M | 773k | 197k | 576k | 3.3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (66%) | 3.57M | 1.77M | 951k | 823k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (61%) | 3.27M | 1.36M | 564k | 798k | 2.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (47%) | 2.63M | 1.97M | 591k | 1.38M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (59%) | 2.62M | 1.57M | 866k | 705k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (49%) | 2.17M | 732k | 824k | -92k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (74%) | 1.80M | 972k | 974k | -2k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (62%) | 1.80M | 1.17M | 605k | 566k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (57%) | 1.65M | 790k | 840k | -50k | 1.2 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (179%) | 4.62M | 1.85M | 2.65M | -805k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -679k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (83%) | 4.32M | 2.14M | 1.21M | 923k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (81%) | 3.61M | 2.20M | 1.14M | 1.06M | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (83%) | 2.76M | 1.76M | 641k | 1.12M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (106%) | 2.15M | 1.09M | 1.89M | -797k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -542k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (99%) | 1.72M | 771k | 985k | -214k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (88%) | 297k | 148k | 1.37M | -1.22M | 2.7 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; takes 35% of physical damage but 96% of earth: an earth-bond weapon fits better |

## Levels 300–350

Best safe XP: Were Lions (3.16M). Best safe profit: Were Lions (1.64M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (39%) | 3.16M | 2.36M | 719k | 1.64M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (15%) | 2.58M | 2.01M | 437k | 1.57M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | 2.50M | 1.32M | 337k | 980k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.75M | 755k | 272k | 483k | 4.1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit with pulls of up to 2: 515k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (5%) | 1.19M | 854k | 242k | 611k | 3.3 | Stonerefiner 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (69%) | 5.31M | 2.63M | 1.46M | 1.17M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | 4.71M | 2.86M | 1.53M | 1.33M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.43M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (53%) | 4.50M | 1.87M | 729k | 1.15M | 2.9 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (55%) | 4.43M | 2.20M | 1.15M | 1.04M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (69%) | 3.39M | 2.17M | 807k | 1.36M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (49%) | 3.27M | 1.96M | 1.10M | 858k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (57%) | 3.13M | 1.50M | 1.40M | 99k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (41%) | 2.77M | 935k | 1.08M | -143k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (61%) | 2.26M | 1.22M | 1.21M | 13k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (52%) | 2.24M | 1.46M | 798k | 661k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (73%) | 371k | 183k | 1.78M | -1.60M | 2.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (149%) | 5.67M | 2.26M | 3.17M | -912k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -777k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (88%) | 2.72M | 1.38M | 2.37M | -992k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -672k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (82%) | 2.24M | 1.00M | 1.26M | -255k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

Best safe XP: Summer Court (3.89M). Best safe profit: Were Lions (1.77M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 3.89M | 1.93M | 988k | 944k | 2.3 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 3.38M | 1.41M | 626k | 784k | 1.8 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (33%) | 3.26M | 2.44M | 671k | 1.77M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (35%) | 3.21M | 1.93M | 987k | 938k | 2.2 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 2.93M | 987k | 1.03M | -41k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (13%) | 2.61M | 2.03M | 420k | 1.61M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (9%) | 2.54M | 1.34M | 325k | 1.01M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (40%) | 2.24M | 1.08M | 1.06M | 20k | 1.2 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (11%) | 1.76M | 760k | 259k | 501k | 4.1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (58%) | 5.60M | 2.77M | 1.36M | 1.41M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (63%) | 4.89M | 2.98M | 1.40M | 1.58M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.67M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (73%) | 4.31M | 2.67M | 880k | 1.79M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (79%) | 3.52M | 1.58M | 1.74M | -162k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit with pulls of up to 2: -83k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (59%) | 3.39M | 2.17M | 752k | 1.41M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (55%) | 3.01M | 1.95M | 856k | 1.10M | 2.0 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (75%) | 2.84M | 1.44M | 2.24M | -802k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -531k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (52%) | 2.39M | 1.29M | 1.11M | 178k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (62%) | 406k | 202k | 2.33M | -2.13M | 2.4 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.89M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (128%) | 5.90M | 2.36M | 3.04M | -687k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -579k/h |

## Levels 400–450

Best safe XP: Asura Mirror (4.83M). Best safe profit: Were Lions (1.97M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.83M | 2.01M | 647k | 1.36M | 2.9 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 4.71M | 2.34M | 999k | 1.34M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 3.68M | 2.23M | 1.09M | 1.13M | 1.9 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 2.20M | 1.50M | 990k | 510k | 1.6 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (51%) | 5.64M | 2.79M | 1.24M | 1.55M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (77%) | 5.41M | 3.21M | 1.51M | 1.70M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (62%) | 5.08M | 2.42M | 1.34M | 1.08M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (58%) | 5.07M | 3.08M | 1.44M | 1.65M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.86M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (59%) | 5.02M | 2.52M | 1.33M | 1.20M | 4.3 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (63%) | 4.50M | 2.78M | 832k | 1.95M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (76%) | 4.28M | 2.59M | 1.32M | 1.26M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (70%) | 3.93M | 2.42M | 1.68M | 734k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (57%) | 3.62M | 2.02M | 1.36M | 660k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (54%) | 3.09M | 1.78M | 1.17M | 603k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (46%) | 2.56M | 1.54M | 1.08M | 460k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (48%) | 1.96M | 1.29M | 1.07M | 219k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (94%) | 3.79M | 2.17M | 2.90M | -735k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 2: -650k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Summer Court (5.15M). Best safe profit: Were Lions (2.07M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (40%) | 5.15M | 2.56M | 979k | 1.58M | 3.2 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 4.92M | 2.05M | 608k | 1.44M | 2.9 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (33%) | 3.86M | 2.33M | 1.05M | 1.28M | 1.9 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 3.16M | 2.16M | 1.15M | 1.01M | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (52%) | 6.36M | 3.15M | 1.40M | 1.75M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.77M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (68%) | 5.62M | 3.33M | 1.41M | 1.92M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (53%) | 5.32M | 2.67M | 1.32M | 1.35M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.38M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 5.24M | 2.50M | 1.24M | 1.26M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (51%) | 5.24M | 3.19M | 1.33M | 1.86M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.06M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | 4.59M | 2.84M | 773k | 2.07M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (68%) | 4.43M | 2.68M | 1.23M | 1.45M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (62%) | 4.04M | 2.49M | 1.57M | 916k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (50%) | 3.77M | 2.11M | 1.26M | 841k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (48%) | 3.19M | 1.84M | 1.11M | 726k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (41%) | 2.65M | 1.60M | 1.04M | 559k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (42%) | 2.07M | 1.36M | 1.03M | 325k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (83%) | 3.96M | 2.26M | 2.80M | -533k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -289k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Winter Court (6.05M). Best safe profit: Were Lions (2.13M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 6.05M | 3.00M | 1.04M | 1.95M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 5.49M | 2.73M | 948k | 1.78M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 5.47M | 2.28M | 595k | 1.68M | 4.3 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 5.11M | 3.11M | 1.02M | 2.10M | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 4.66M | 2.34M | 970k | 1.37M | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 4.24M | 2.56M | 1.02M | 1.54M | 2.1 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.27M | 2.23M | 1.10M | 1.13M | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (36%) | 2.77M | 1.67M | 1.00M | 670k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 2.71M | 1.51M | 947k | 563k | 1.4 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 2.12M | 1.39M | 982k | 404k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (61%) | 5.81M | 3.44M | 1.31M | 2.13M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (49%) | 5.42M | 2.58M | 1.14M | 1.44M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 4.63M | 2.87M | 721k | 2.15M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (61%) | 4.59M | 2.77M | 1.13M | 1.64M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (78%) | 4.25M | 2.43M | 2.85M | -420k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -140k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (56%) | 4.17M | 2.57M | 1.47M | 1.10M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (43%) | 3.39M | 1.95M | 1.08M | 871k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Winter Court (6.26M). Best safe profit: Prison -3 (2.38M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 6.26M | 3.10M | 972k | 2.13M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (40%) | 5.71M | 1.92M | 1.14M | 781k | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (33%) | 5.60M | 2.78M | 894k | 1.89M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | 5.56M | 2.32M | 558k | 1.76M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.17M | 2.46M | 1.02M | 1.44M | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (34%) | 4.82M | 2.42M | 928k | 1.49M | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 4.51M | 2.72M | 979k | 1.74M | 2.3 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 4.09M | 2.79M | 1.19M | 1.59M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 3.50M | 2.02M | 1.04M | 978k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (33%) | 2.87M | 1.73M | 968k | 761k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (36%) | 2.82M | 1.58M | 916k | 659k | 1.4 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 2.23M | 1.46M | 955k | 508k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (80%) | 6.68M | 2.67M | 2.57M | 95k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 4: 182k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (55%) | 5.96M | 3.54M | 1.20M | 2.33M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (56%) | 4.74M | 2.86M | 1.07M | 1.80M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (71%) | 4.44M | 2.54M | 2.76M | -220k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 6k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (50%) | 4.33M | 2.67M | 1.37M | 1.29M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (6.83M). Best safe profit: Prison -3 (2.49M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (38%) | 6.83M | 3.38M | 1.06M | 2.33M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (36%) | 5.88M | 1.98M | 1.09M | 892k | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (39%) | 5.81M | 2.92M | 1.02M | 1.90M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (30%) | 5.75M | 2.85M | 851k | 2.00M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.73M | 2.73M | 1.03M | 1.70M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | 5.67M | 3.45M | 1.04M | 2.41M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.49M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 4.79M | 2.89M | 955k | 1.94M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 4.22M | 2.88M | 1.13M | 1.75M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 4.14M | 2.31M | 1.08M | 1.23M | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (38%) | 3.97M | 2.39M | 1.10M | 1.29M | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 3.63M | 2.09M | 1.01M | 1.09M | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (31%) | 2.29M | 1.50M | 918k | 582k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | 6.77M | 2.70M | 2.34M | 360k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | 6.13M | 3.64M | 1.11M | 2.53M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (61%) | 5.44M | 3.29M | 1.24M | 2.05M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (65%) | 4.58M | 2.62M | 2.64M | -21k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 150k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (46%) | 4.45M | 2.73M | 1.27M | 1.47M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (7.02M). Best safe profit: Prison -3 (2.63M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (35%) | 7.02M | 3.48M | 976k | 2.50M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 6.05M | 3.04M | 1.00M | 2.03M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (33%) | 6.02M | 2.03M | 1.05M | 985k | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (28%) | 6.01M | 2.98M | 818k | 2.16M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 5.93M | 2.82M | 993k | 1.83M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | 5.86M | 3.57M | 996k | 2.57M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.63M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 4.97M | 3.00M | 926k | 2.08M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 4.89M | 2.73M | 1.12M | 1.60M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 4.41M | 2.66M | 1.08M | 1.58M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | 4.37M | 2.98M | 1.08M | 1.90M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (32%) | 3.76M | 2.17M | 974k | 1.19M | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 3.45M | 2.26M | 1.13M | 1.14M | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (39%) | 3.43M | 2.11M | 912k | 1.19M | 2.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (68%) | 7.00M | 2.79M | 2.34M | 459k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 541k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (46%) | 6.30M | 3.74M | 1.03M | 2.71M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (56%) | 5.61M | 3.39M | 1.15M | 2.24M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 4.77M | 2.72M | 2.54M | 178k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 296k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (7.16M). Best safe profit: Prison -3 (2.75M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (32%) | 7.16M | 3.55M | 931k | 2.62M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (38%) | 6.38M | 2.15M | 1.03M | 1.12M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 6.34M | 3.02M | 1.01M | 2.01M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 6.21M | 3.12M | 963k | 2.15M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (25%) | 6.03M | 2.99M | 779k | 2.21M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | 6.02M | 3.67M | 958k | 2.71M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.75M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 5.37M | 3.00M | 1.17M | 1.83M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 5.37M | 3.09M | 1.20M | 1.89M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | 5.13M | 3.10M | 899k | 2.20M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (39%) | 4.69M | 2.89M | 1.08M | 1.81M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 4.61M | 2.78M | 1.05M | 1.73M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 4.58M | 3.13M | 1.10M | 2.03M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 4.23M | 2.77M | 1.30M | 1.48M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (63%) | 7.16M | 2.86M | 2.24M | 622k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 702k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (43%) | 6.49M | 3.85M | 993k | 2.86M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (52%) | 5.78M | 3.49M | 1.07M | 2.42M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (55%) | 4.92M | 2.81M | 2.45M | 361k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 443k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (7.35M). Best safe profit: True Asura (2.96M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 7.35M | 3.64M | 888k | 2.75M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 6.59M | 3.91M | 949k | 2.96M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 6.53M | 2.20M | 988k | 1.21M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 6.46M | 3.08M | 967k | 2.11M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 6.35M | 3.19M | 919k | 2.27M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (23%) | 6.20M | 3.08M | 745k | 2.33M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (29%) | 6.15M | 3.74M | 916k | 2.83M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.89M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 5.56M | 3.20M | 1.17M | 2.03M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (35%) | 5.47M | 3.05M | 1.08M | 1.97M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (30%) | 5.30M | 3.20M | 875k | 2.33M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (36%) | 4.87M | 3.00M | 1.03M | 1.97M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | 4.75M | 2.86M | 1.02M | 1.85M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 4.68M | 3.19M | 1.05M | 2.14M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 4.56M | 2.98M | 1.36M | 1.62M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 1.64M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | 4.26M | 2.58M | 805k | 1.77M | 2.8 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (58%) | 7.26M | 2.90M | 2.03M | 876k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (51%) | 5.09M | 2.91M | 2.35M | 558k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 638k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (7.49M). Best safe profit: True Asura (3.12M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 7.49M | 3.71M | 845k | 2.86M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (37%) | 6.80M | 4.03M | 916k | 3.12M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (33%) | 6.75M | 2.28M | 952k | 1.32M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 6.68M | 3.85M | 1.38M | 2.46M | 2.7 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (54%) | 7.46M | 2.98M | 2.01M | 969k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.05M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (59%) | 5.43M | 875k | 2.14M | -1.26M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -640k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (96%) | 7.55M | 4.62M | 3.34M | 1.27M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.33M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (116%) | 6.99M | 4.44M | 5.10M | -661k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -395k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (136%) | 6.94M | 4.69M | 5.52M | -832k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -296k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (138%) | 6.82M | 3.64M | 6.82M | -3.18M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.49M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (140%) | 6.46M | 5.14M | 6.58M | -1.44M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -589k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (99%) | 5.80M | 3.38M | 3.97M | -591k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -252k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (96%) | 5.38M | 2.73M | 4.40M | -1.67M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -773k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (105%) | 4.02M | 2.53M | 3.13M | -597k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (115%) | 3.40M | 1.87M | 5.78M | -3.90M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.32M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (7.63M). Best safe profit: True Asura (3.22M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (26%) | 7.63M | 3.78M | 808k | 2.97M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 7.21M | 4.15M | 1.47M | 2.68M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (35%) | 6.92M | 4.10M | 879k | 3.22M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (30%) | 6.88M | 2.32M | 917k | 1.40M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (51%) | 7.51M | 3.00M | 1.79M | 1.21M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (55%) | 5.55M | 895k | 2.03M | -1.13M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -589k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (91%) | 7.76M | 4.75M | 3.25M | 1.50M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.54M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (109%) | 7.17M | 4.55M | 4.98M | -430k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -219k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (128%) | 7.15M | 4.84M | 5.43M | -593k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -82k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (130%) | 7.05M | 3.76M | 6.72M | -2.97M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.34M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (132%) | 6.67M | 5.31M | 6.49M | -1.18M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -412k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (93%) | 5.96M | 3.47M | 3.87M | -399k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -94k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (91%) | 5.52M | 2.80M | 4.27M | -1.47M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -627k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (99%) | 4.14M | 2.61M | 3.04M | -425k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (108%) | 3.51M | 1.93M | 5.68M | -3.74M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.20M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (7.81M). Best safe profit: True Asura (3.38M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (24%) | 7.81M | 3.87M | 790k | 3.08M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 7.47M | 4.30M | 1.42M | 2.88M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (33%) | 7.14M | 4.23M | 853k | 3.38M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (29%) | 7.03M | 3.35M | 868k | 2.48M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (48%) | 7.84M | 3.13M | 1.82M | 1.31M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.38M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (52%) | 5.74M | 925k | 1.94M | -1.01M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -537k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (85%) | 7.98M | 4.88M | 3.15M | 1.73M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.77M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (103%) | 7.38M | 4.69M | 4.86M | -177k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -25k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (120%) | 7.38M | 4.99M | 5.32M | -331k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 150k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (122%) | 7.30M | 3.89M | 6.66M | -2.77M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.19M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (124%) | 6.89M | 5.48M | 6.36M | -881k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -214k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (88%) | 6.16M | 3.59M | 3.80M | -210k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 63k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (85%) | 5.70M | 2.89M | 4.18M | -1.29M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -486k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (93%) | 4.27M | 2.69M | 2.95M | -257k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (102%) | 3.63M | 2.00M | 5.58M | -3.59M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.08M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (8.07M). Best safe profit: True Asura (3.73M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (23%) | 8.07M | 4.00M | 765k | 3.23M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 7.77M | 4.61M | 871k | 3.73M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 7.63M | 4.39M | 1.33M | 3.06M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (27%) | 7.17M | 2.42M | 860k | 1.56M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (45%) | 7.98M | 3.19M | 1.72M | 1.46M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.54M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (49%) | 5.92M | 955k | 1.87M | -916k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -492k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (81%) | 8.18M | 5.00M | 3.06M | 1.94M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.97M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (114%) | 7.58M | 5.12M | 5.22M | -100k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 355k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (97%) | 7.58M | 4.81M | 4.77M | 41k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 141k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (116%) | 7.46M | 3.98M | 6.51M | -2.54M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.05M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (118%) | 7.07M | 5.63M | 6.25M | -629k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -47k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (83%) | 6.34M | 3.70M | 3.73M | -29k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 209k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (81%) | 5.86M | 2.97M | 4.09M | -1.12M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -352k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (88%) | 4.38M | 2.77M | 2.86M | -95k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (96%) | 3.73M | 2.06M | 5.49M | -3.44M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.97M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: True Asura (8.62M). Best safe profit: True Asura (4.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 8.62M | 5.11M | 915k | 4.20M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (22%) | 8.14M | 4.03M | 731k | 3.30M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (33%) | 7.85M | 4.52M | 1.25M | 3.27M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (25%) | 7.36M | 2.48M | 835k | 1.64M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (77%) | 8.37M | 5.12M | 2.96M | 2.16M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 2.18M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (43%) | 8.12M | 3.24M | 1.62M | 1.62M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.70M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (79%) | 6.51M | 3.79M | 3.63M | 160k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 366k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (47%) | 6.07M | 979k | 1.77M | -794k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -447k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (77%) | 6.03M | 3.06M | 3.99M | -931k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -206k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (108%) | 7.80M | 5.28M | 5.14M | 137k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 569k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (92%) | 7.74M | 4.92M | 4.65M | 269k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 2: 322k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (110%) | 7.67M | 4.09M | 6.40M | -2.31M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -889k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (112%) | 7.28M | 5.79M | 6.16M | -373k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: 129k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (83%) | 4.54M | 2.87M | 2.80M | 71k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (91%) | 3.86M | 2.12M | 5.41M | -3.29M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.84M/h |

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
