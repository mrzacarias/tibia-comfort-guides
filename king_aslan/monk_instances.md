# King Aslan instanced hunts: monk (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo monk makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a monk and calibrated on tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical monk handles safely: 50: 369k (Ravenous Lava Lurker); 100: 1.65M (Ravenous Lava Lurker); 150: 1.82M (Hero Fortress); 200: 1.92M (Hero Fortress); 250: 2.21M (Iksupan); 300: 2.58M (Iksupan); 400: 4.10M (Summer Court); 500: 5.97M (Winter Court); 600: 6.83M (Winter Court); 800: 7.49M (Winter Court); 1000: 8.14M (Winter Court).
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

Best safe XP: Ravenous Lava Lurker (369k). Best safe profit: Cyclop Edron (-16k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (40%) | 369k | 0 | 297k | -297k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (38%) | 301k | 92k | 108k | -16k | 3.1 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (54%) | 515k | 370k | 168k | 203k | 3.5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (505%) | 749k | 463k | 1.25M | -786k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -734k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Deadly (92%) | 447k | 229k | 256k | -27k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (96%) | 400k | 211k | 447k | -236k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.65M). Best safe profit: Stonerefiner (533k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (24%) | 1.65M | 0 | 594k | -594k | 2.0 | **more than one potion a second: not huntable like this**; Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -79k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (37%) | 1.35M | 714k | 370k | 344k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (19%) | 980k | 704k | 171k | 533k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (16%) | 489k | 149k | 137k | 12k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (64%) | 924k | 473k | 208k | 265k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (73%) | 7k | 4k | 908k | -904k | 1.1 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes 15% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (252%) | 2.31M | 1.43M | 1.04M | 388k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

## Levels 150–200

Best safe XP: Hero Fortress (1.82M). Best safe profit: Hero Fortress (612k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (30%) | 1.82M | 960k | 350k | 610k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (15%) | 1.65M | 0 | 460k | -460k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -36k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (27%) | 1.41M | 687k | 306k | 381k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | 1.00M | 719k | 183k | 536k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (38%) | 920k | 471k | 183k | 289k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (10%) | 528k | 161k | 133k | 28k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (88%) | 2.04M | 1.53M | 684k | 843k | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (137%) | 1.24M | 671k | 1.02M | -352k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better; most profit one group at a time: -319k/h |

No numbers here: Burster Spectre.

## Levels 200–250

Best safe XP: Hero Fortress (1.92M). Best safe profit: Hero Fortress (720k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (20%) | 1.92M | 1.01M | 293k | 720k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (11%) | 1.85M | 0 | 414k | -414k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -7k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (18%) | 1.47M | 716k | 258k | 458k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | 981k | 705k | 180k | 525k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (31%) | 967k | 495k | 168k | 327k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (8%) | 518k | 158k | 123k | 35k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (64%) | 2.21M | 1.66M | 585k | 1.07M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (101%) | 1.43M | 769k | 931k | -162k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |

No numbers here: Burster Spectre.

## Levels 250–300

Best safe XP: Iksupan (2.21M). Best safe profit: Iksupan (1.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (22%) | 2.21M | 1.73M | 367k | 1.36M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (15%) | 2.21M | 1.16M | 297k | 866k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (14%) | 1.57M | 766k | 241k | 524k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (7%) | 1.08M | 773k | 197k | 576k | 3.3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (70%) | 3.57M | 1.77M | 1.00M | 770k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (65%) | 3.27M | 1.36M | 583k | 779k | 2.4 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (50%) | 2.63M | 1.97M | 615k | 1.36M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (53%) | 2.48M | 1.48M | 855k | 630k | 2.2 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (51%) | 2.17M | 732k | 841k | -109k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (80%) | 1.80M | 972k | 1.04M | -64k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (66%) | 1.80M | 1.17M | 624k | 546k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (59%) | 1.65M | 790k | 853k | -63k | 1.2 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (187%) | 4.62M | 1.85M | 2.79M | -942k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -795k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (86%) | 4.32M | 2.14M | 1.27M | 867k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (85%) | 3.61M | 2.20M | 1.19M | 1.01M | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (87%) | 2.76M | 1.76M | 662k | 1.10M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (108%) | 2.15M | 1.09M | 1.94M | -854k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -576k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (105%) | 1.72M | 771k | 1.03M | -261k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (91%) | 297k | 148k | 1.42M | -1.27M | 2.7 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; takes 35% of physical damage but 96% of earth: an earth-bond weapon fits better |

## Levels 300–350

Best safe XP: Iksupan (2.58M). Best safe profit: Iksupan (1.56M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (18%) | 2.58M | 2.01M | 448k | 1.56M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | 2.50M | 1.32M | 348k | 970k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | 1.74M | 768k | 266k | 502k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (6%) | 1.19M | 854k | 242k | 611k | 3.3 | Stonerefiner 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (71%) | 5.31M | 2.63M | 1.53M | 1.10M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (77%) | 4.71M | 2.86M | 1.60M | 1.26M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.37M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (56%) | 4.50M | 1.87M | 754k | 1.12M | 2.9 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (58%) | 4.43M | 2.20M | 1.22M | 976k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (73%) | 3.39M | 2.17M | 831k | 1.33M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (52%) | 3.27M | 1.96M | 1.14M | 817k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (41%) | 3.16M | 2.36M | 746k | 1.62M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (42%) | 2.77M | 935k | 1.10M | -163k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (66%) | 2.26M | 1.22M | 1.28M | -64k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (55%) | 2.24M | 1.46M | 819k | 639k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (48%) | 2.13M | 1.02M | 1.12M | -101k | 1.2 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (75%) | 371k | 183k | 1.85M | -1.67M | 2.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (156%) | 5.67M | 2.26M | 3.34M | -1.08M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -917k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (97%) | 3.36M | 1.51M | 1.95M | -444k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -317k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (90%) | 2.72M | 1.38M | 2.44M | -1.06M | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -716k/h |

## Levels 350–400

Best safe XP: Asura Mirror (3.38M). Best safe profit: Were Lions (1.75M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.38M | 1.41M | 638k | 772k | 1.8 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (35%) | 3.26M | 2.44M | 695k | 1.75M | 3.1 | **more than one potion a second: not huntable like this**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (37%) | 3.21M | 1.93M | 1.02M | 904k | 2.2 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 2.93M | 987k | 1.05M | -60k | 1.4 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (15%) | 2.61M | 2.03M | 427k | 1.61M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | 2.54M | 1.34M | 327k | 1.01M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (12%) | 1.76M | 774k | 252k | 521k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (61%) | 5.60M | 2.77M | 1.43M | 1.35M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (66%) | 4.89M | 2.98M | 1.47M | 1.51M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.61M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (49%) | 4.59M | 2.28M | 1.10M | 1.18M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (75%) | 4.31M | 2.67M | 919k | 1.75M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (62%) | 3.39M | 2.17M | 773k | 1.39M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (50%) | 3.27M | 1.57M | 1.32M | 250k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (76%) | 2.84M | 1.44M | 2.31M | -873k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -574k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (48%) | 2.41M | 1.57M | 783k | 784k | 1.6 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (56%) | 2.39M | 1.29M | 1.19M | 102k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (64%) | 406k | 202k | 2.43M | -2.23M | 2.4 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.98M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (133%) | 5.90M | 2.36M | 3.21M | -849k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -717k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (83%) | 3.52M | 1.58M | 1.83M | -257k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit with pulls of up to 2: -164k/h |

## Levels 400–450

Best safe XP: Summer Court (4.10M). Best safe profit: Were Lions (1.91M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.10M | 2.04M | 978k | 1.06M | 2.3 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 3.68M | 2.23M | 1.12M | 1.11M | 1.9 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (53%) | 5.64M | 2.79M | 1.31M | 1.49M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (79%) | 5.41M | 3.21M | 1.57M | 1.64M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (60%) | 5.07M | 3.08M | 1.51M | 1.58M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.80M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (62%) | 4.77M | 2.40M | 1.31M | 1.08M | 3.9 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | 4.69M | 2.24M | 1.26M | 980k | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (65%) | 4.50M | 2.78M | 858k | 1.93M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (73%) | 3.93M | 2.42M | 1.78M | 637k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (55%) | 3.74M | 2.39M | 753k | 1.64M | 1.7 | **more than one potion a second: not huntable like this**; Fury 100% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (60%) | 3.62M | 2.02M | 1.42M | 595k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (57%) | 3.09M | 1.78M | 1.23M | 546k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (49%) | 3.04M | 2.07M | 1.24M | 833k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (45%) | 2.56M | 1.54M | 1.08M | 459k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (50%) | 1.96M | 1.29M | 1.09M | 199k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (81%) | 4.28M | 2.59M | 1.42M | 1.17M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (100%) | 3.79M | 2.17M | 3.11M | -940k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 2: -827k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Asura Mirror (4.92M). Best safe profit: Were Lions (2.04M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 4.92M | 2.05M | 628k | 1.42M | 2.9 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.87M | 2.42M | 975k | 1.44M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (34%) | 3.86M | 2.33M | 1.08M | 1.25M | 1.9 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 2.65M | 1.60M | 1.04M | 558k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (37%) | 2.30M | 1.57M | 980k | 588k | 1.6 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (54%) | 6.36M | 3.15M | 1.46M | 1.68M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.71M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (70%) | 5.62M | 3.33M | 1.47M | 1.86M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (57%) | 5.32M | 2.67M | 1.43M | 1.24M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.28M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (58%) | 5.24M | 2.50M | 1.32M | 1.17M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (53%) | 5.24M | 3.19M | 1.39M | 1.80M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.01M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (58%) | 4.59M | 2.84M | 798k | 2.04M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (72%) | 4.43M | 2.68M | 1.32M | 1.36M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (65%) | 4.04M | 2.49M | 1.67M | 821k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (53%) | 3.77M | 2.11M | 1.33M | 776k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (50%) | 3.19M | 1.84M | 1.14M | 697k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (44%) | 2.07M | 1.36M | 1.05M | 307k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (89%) | 3.96M | 2.26M | 3.00M | -737k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -418k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Winter Court (5.97M). Best safe profit: Were Lions (2.11M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 5.97M | 2.96M | 1.07M | 1.88M | 4.3 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 5.49M | 2.73M | 984k | 1.74M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 5.34M | 2.23M | 598k | 1.63M | 3.4 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 4.51M | 1.52M | 1.10M | 418k | 2.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 4.24M | 2.56M | 1.05M | 1.52M | 2.1 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 3.27M | 2.23M | 1.13M | 1.10M | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 2.77M | 1.67M | 1.00M | 670k | 1.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 2.12M | 1.39M | 999k | 387k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (63%) | 5.81M | 3.44M | 1.37M | 2.07M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (51%) | 5.49M | 2.75M | 1.32M | 1.43M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.47M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (52%) | 5.42M | 2.58M | 1.23M | 1.36M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (52%) | 4.63M | 2.87M | 743k | 2.12M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (65%) | 4.59M | 2.77M | 1.22M | 1.55M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (58%) | 4.17M | 2.57M | 1.56M | 1.01M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (80%) | 4.13M | 2.36M | 2.89M | -532k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -268k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (47%) | 3.89M | 2.17M | 1.22M | 950k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (45%) | 3.39M | 1.95M | 1.11M | 843k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Winter Court (6.26M). Best safe profit: Prison -3 (2.35M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (37%) | 6.26M | 3.10M | 1.01M | 2.09M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (35%) | 5.60M | 2.78M | 927k | 1.85M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 5.56M | 2.32M | 578k | 1.74M | 4.3 | **more than one potion a second: not huntable like this**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 5.55M | 3.38M | 1.03M | 2.35M | 3.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 5.17M | 2.46M | 1.05M | 1.41M | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 4.82M | 2.42M | 968k | 1.45M | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (31%) | 4.74M | 1.60M | 1.06M | 535k | 2.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (38%) | 4.51M | 2.72M | 1.00M | 1.72M | 2.3 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 3.82M | 2.30M | 1.14M | 1.17M | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 3.50M | 2.02M | 1.07M | 952k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (35%) | 3.35M | 2.29M | 1.09M | 1.20M | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 2.82M | 1.58M | 937k | 639k | 1.4 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (35%) | 2.23M | 1.46M | 972k | 492k | 1.5 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (57%) | 5.96M | 3.54M | 1.26M | 2.27M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (59%) | 4.74M | 2.86M | 1.12M | 1.74M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (76%) | 4.44M | 2.54M | 2.97M | -434k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -122k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (53%) | 4.33M | 2.67M | 1.47M | 1.20M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (6.83M). Best safe profit: Prison -3 (2.46M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 6.83M | 3.38M | 1.12M | 2.26M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (38%) | 5.88M | 1.98M | 1.12M | 864k | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (32%) | 5.75M | 2.85M | 882k | 1.97M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (39%) | 5.67M | 3.45M | 1.07M | 2.38M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.46M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.40M | 2.71M | 979k | 1.73M | 3.9 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 5.31M | 2.53M | 1.01M | 1.52M | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 4.79M | 2.89M | 980k | 1.91M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 4.22M | 2.88M | 1.19M | 1.69M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 4.20M | 2.53M | 1.11M | 1.42M | 2.2 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 4.14M | 2.31M | 1.11M | 1.20M | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 3.63M | 2.09M | 1.03M | 1.06M | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 3.37M | 2.21M | 1.21M | 992k | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (77%) | 6.77M | 2.70M | 2.49M | 213k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (52%) | 6.13M | 3.64M | 1.17M | 2.47M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (64%) | 5.44M | 3.29M | 1.35M | 1.94M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (69%) | 4.58M | 2.62M | 2.85M | -232k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 23k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (48%) | 4.45M | 2.73M | 1.36M | 1.37M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (7.02M). Best safe profit: Prison -3 (2.61M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 7.02M | 3.48M | 1.02M | 2.46M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 6.02M | 2.03M | 1.07M | 959k | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (29%) | 6.01M | 2.98M | 848k | 2.13M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 5.97M | 3.00M | 1.02M | 1.98M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 5.93M | 2.82M | 1.03M | 1.80M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (36%) | 5.86M | 3.57M | 1.02M | 2.55M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.61M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 4.97M | 3.00M | 949k | 2.05M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 4.89M | 2.73M | 1.19M | 1.54M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (38%) | 4.41M | 2.66M | 1.08M | 1.58M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (35%) | 4.37M | 2.98M | 1.13M | 1.85M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (34%) | 3.76M | 2.17M | 999k | 1.17M | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 3.45M | 2.26M | 1.15M | 1.11M | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (70%) | 7.00M | 2.79M | 2.49M | 308k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 4: 396k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (48%) | 6.30M | 3.74M | 1.07M | 2.67M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (59%) | 5.61M | 3.39M | 1.25M | 2.14M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (64%) | 4.77M | 2.72M | 2.76M | -33k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 169k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (44%) | 4.60M | 2.83M | 1.27M | 1.56M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (7.16M). Best safe profit: Prison -3 (2.73M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | 7.16M | 3.55M | 957k | 2.59M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 6.38M | 2.15M | 1.05M | 1.10M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 6.33M | 3.02M | 1.03M | 1.99M | 4.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 6.21M | 3.12M | 1.01M | 2.11M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (27%) | 6.03M | 2.99M | 807k | 2.19M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (33%) | 6.02M | 3.67M | 985k | 2.68M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.73M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 5.37M | 3.00M | 1.25M | 1.75M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 5.37M | 3.09M | 1.29M | 1.80M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (33%) | 5.13M | 3.10M | 922k | 2.17M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 4.61M | 2.78M | 1.05M | 1.73M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (40%) | 4.56M | 2.80M | 1.10M | 1.70M | 2.9 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (32%) | 4.50M | 3.07M | 1.09M | 1.98M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 4.23M | 2.77M | 1.36M | 1.41M | 2.9 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (65%) | 7.16M | 2.86M | 2.39M | 473k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 558k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (44%) | 6.49M | 3.85M | 1.02M | 2.83M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (55%) | 5.78M | 3.49M | 1.17M | 2.32M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 4.92M | 2.81M | 2.66M | 152k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 302k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (7.35M). Best safe profit: Prison -3 (2.87M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (31%) | 7.35M | 3.64M | 914k | 2.72M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (36%) | 6.53M | 2.20M | 1.01M | 1.19M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 6.46M | 3.08M | 1.00M | 2.08M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | 6.35M | 3.19M | 960k | 2.22M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (25%) | 6.20M | 3.08M | 772k | 2.30M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (30%) | 6.15M | 3.74M | 941k | 2.80M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.87M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (37%) | 5.56M | 3.20M | 1.20M | 2.00M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (37%) | 5.47M | 3.05M | 1.13M | 1.92M | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (31%) | 5.30M | 3.20M | 896k | 2.31M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (38%) | 4.87M | 3.00M | 1.08M | 1.91M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (36%) | 4.75M | 2.86M | 1.02M | 1.85M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (39%) | 4.68M | 3.19M | 1.09M | 2.10M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 4.56M | 2.98M | 1.43M | 1.55M | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 1.58M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (61%) | 7.26M | 2.90M | 2.17M | 734k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (41%) | 6.59M | 3.91M | 972k | 2.94M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (52%) | 5.90M | 3.57M | 1.07M | 2.50M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (55%) | 5.09M | 2.91M | 2.56M | 349k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 448k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (7.49M). Best safe profit: True Asura (3.09M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (29%) | 7.49M | 3.71M | 869k | 2.84M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (38%) | 6.80M | 4.03M | 937k | 3.09M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 6.75M | 2.28M | 975k | 1.30M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 6.64M | 3.17M | 966k | 2.20M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (57%) | 7.46M | 2.98M | 2.15M | 824k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 907k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (58%) | 5.43M | 875k | 2.11M | -1.23M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -633k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (99%) | 7.55M | 4.62M | 3.48M | 1.14M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.20M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (118%) | 6.99M | 4.44M | 5.28M | -846k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -523k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (134%) | 6.94M | 4.69M | 5.52M | -830k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -295k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (140%) | 6.46M | 5.14M | 6.69M | -1.55M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -653k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (103%) | 5.80M | 3.38M | 4.18M | -801k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -409k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (135%) | 5.76M | 3.07M | 5.61M | -2.54M | 2.7 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.53M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (98%) | 5.38M | 2.73M | 4.55M | -1.82M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -868k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (106%) | 4.02M | 2.53M | 3.21M | -681k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (120%) | 3.40M | 1.87M | 6.13M | -4.25M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.55M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (7.63M). Best safe profit: True Asura (3.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (27%) | 7.63M | 3.78M | 831k | 2.94M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 7.00M | 4.03M | 1.44M | 2.59M | 2.8 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (36%) | 6.92M | 4.10M | 899k | 3.20M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (32%) | 6.88M | 2.32M | 940k | 1.38M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (53%) | 7.51M | 3.00M | 1.93M | 1.07M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (55%) | 5.55M | 895k | 2.00M | -1.10M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -582k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (93%) | 7.76M | 4.75M | 3.38M | 1.37M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.42M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (111%) | 7.17M | 4.55M | 5.17M | -614k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -346k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (126%) | 7.15M | 4.84M | 5.43M | -592k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -83k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (130%) | 7.05M | 3.76M | 6.81M | -3.05M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.39M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (132%) | 6.67M | 5.31M | 6.61M | -1.30M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -476k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (97%) | 5.96M | 3.47M | 4.08M | -609k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -251k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (92%) | 5.52M | 2.80M | 4.43M | -1.63M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -723k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (100%) | 4.14M | 2.61M | 3.12M | -510k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (113%) | 3.51M | 1.93M | 6.03M | -4.10M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.43M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (7.81M). Best safe profit: True Asura (3.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (25%) | 7.81M | 3.87M | 811k | 3.05M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 7.47M | 4.30M | 1.53M | 2.77M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (34%) | 7.14M | 4.23M | 872k | 3.36M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (31%) | 7.03M | 3.35M | 898k | 2.45M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (50%) | 7.84M | 3.13M | 1.96M | 1.17M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.25M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (52%) | 5.74M | 925k | 1.91M | -985k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -530k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (87%) | 7.98M | 4.88M | 3.28M | 1.60M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.64M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (104%) | 7.38M | 4.69M | 5.05M | -359k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -152k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (119%) | 7.38M | 4.99M | 5.32M | -330k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 148k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (122%) | 7.30M | 3.89M | 6.74M | -2.85M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.24M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (124%) | 6.89M | 5.48M | 6.48M | -995k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -278k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (91%) | 6.16M | 3.59M | 4.01M | -419k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -93k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (87%) | 5.70M | 2.89M | 4.34M | -1.45M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -581k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (94%) | 4.27M | 2.69M | 3.03M | -341k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (106%) | 3.63M | 2.00M | 5.93M | -3.94M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.31M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (8.07M). Best safe profit: True Asura (3.47M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (24%) | 8.07M | 4.00M | 786k | 3.21M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (36%) | 7.63M | 4.39M | 1.44M | 2.95M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (32%) | 7.28M | 4.32M | 844k | 3.47M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (28%) | 7.17M | 2.42M | 881k | 1.54M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (47%) | 7.98M | 3.19M | 1.86M | 1.32M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.40M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (49%) | 5.92M | 955k | 1.84M | -888k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -486k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (83%) | 8.18M | 5.00M | 3.19M | 1.81M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.85M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (112%) | 7.58M | 5.12M | 5.22M | -99k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 354k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (99%) | 7.58M | 4.81M | 4.95M | -140k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 14k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (116%) | 7.46M | 3.98M | 6.60M | -2.62M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.09M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (118%) | 7.07M | 5.63M | 6.37M | -741k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -110k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (87%) | 6.34M | 3.70M | 3.94M | -238k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 53k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (82%) | 5.86M | 2.97M | 4.24M | -1.27M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -447k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (89%) | 4.38M | 2.77M | 2.94M | -179k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (101%) | 3.73M | 2.06M | 5.84M | -3.78M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.19M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Winter Court (8.14M). Best safe profit: True Asura (3.84M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (23%) | 8.14M | 4.03M | 751k | 3.28M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (39%) | 7.93M | 4.70M | 860k | 3.84M | 3.7 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (34%) | 7.85M | 4.52M | 1.36M | 3.16M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (26%) | 7.36M | 2.48M | 855k | 1.63M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (78%) | 8.37M | 5.12M | 3.09M | 2.03M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 2.06M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (45%) | 8.12M | 3.24M | 1.76M | 1.48M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.56M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (46%) | 6.07M | 979k | 1.75M | -766k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -441k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (78%) | 6.03M | 3.06M | 4.14M | -1.08M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -300k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (106%) | 7.80M | 5.28M | 5.14M | 139k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 568k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (94%) | 7.74M | 4.92M | 4.83M | 89k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 192k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (110%) | 7.67M | 4.09M | 6.49M | -2.40M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -934k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (112%) | 7.28M | 5.79M | 6.28M | -485k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: 66k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (82%) | 6.51M | 3.79M | 3.84M | -48k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 210k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (84%) | 4.54M | 2.87M | 2.88M | -13k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (95%) | 3.86M | 2.12M | 5.76M | -3.64M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.06M/h |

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
