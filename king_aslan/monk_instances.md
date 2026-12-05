# King Aslan instanced hunts: monk (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo monk makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a monk and calibrated on tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical monk handles safely: 50: 198k (Cyclop Edron); 100: 715k (Stonerefiner); 150: 2.14M (Ravenous Lava Lurker); 200: 2.08M (Hero Fortress); 250: 2.10M (Hero Fortress); 300: 2.81M (Asura Mirror); 400: 4.24M (Asura Mirror); 500: 4.49M (Asura Mirror); 600: 5.29M (Winter Court); 800: 6.58M (Winter Court); 1000: 7.33M (Winter Court).
- **Danger:** a monk has about two-thirds of a knight's health and fights up close. Instances that hit too hard are marked **Hard** (the worst round takes 40% to 80% of your health) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested monk hunted the Hero instance at about levels 206 to 217, where it shows as Safe (about 33% at 200).
- **The weapon's elemental bond decides a lot.** A monk weapon turns your damage into its bond's element. In the tested Hero hunts an earth-bond weapon (sai of enlightenment) killed a third slower than a physical one (pair of iron fists, 8.9k at NPCs), because Heroes take 50% earth and 90% physical. The numbers use a physical bond; the Notes say when an instance's monsters take clearly more earth or energy, and that bond fits better there.
- **The macro the numbers use** (King Aslan's macro helper, 5 attack slots):
  1. Sweeping Takedown (`exori mas nia`) on 2+ (from level 60), first.
  2. Greater Flurry of Blows (`exori gran mas pug`) on 3+ (from 90).
  3. Flurry of Blows (`exori mas pug`) on 3+.
  4. Thousand Fist Blows (`exori mas amp pug`) on 3+ (from 120).
  5. Chained Penance (`exori med pug`) on 1+ (from 70). Below 70, Double Jab (`exori pug`) on 1+ and Greater Tiger Clash (`exori nia`) on 2+ take the free slots.
  - Stance: Virtue of Justice (`utito virtu`). Virtue of Harmony and Virtue of Sustain killed 9% and 14% slower in the simulator.
  - Healing: `exura` at 95% health, `exura gran` at 85%, `exura gran tio` at 65%; great mana potion at 60% mana, strong health potion at 50% health. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Why Sweeping Takedown goes first:** spenders spend all your harmony (up to 5 points, +8% to +128% damage) and cut your builders' cooldowns by 2 seconds per point. The tested hunts cast it only on 4+, so with 3 monsters the harmony sat full and unused. A pull simulator of the tested hunt gave this order 7% to 14% more kills and about 10% fewer supplies per kill; it isn't tested in game yet.
- **No imbuements in the numbers** (as the tested hunts).
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.5 times slower than the tested monk with the physical weapon (level ~213 to 217, fist 88; the macro casting every 2 seconds, area looting, a dense private instance). With the guide's macro (+10% in the simulator), kills, XP, loot and supplies per hour are 2.8 times the model's, as far as the respawn allows; supplies per kill are cut to 70%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical monk: fist fighting on the public guides' skill path, magic level like a paladin's, the public estimates' monk gear, the Wheel of Destiny's health, the best fist weapon an NPC sells below level 80 and a pair of iron fists (attack 38, physical bond) from 80, no imbuements. Spell damage uses Canary's monk formulas (King Aslan runs on Canary): base power x fist fighting x weapon attack plus level / 5, harmony as Canary counts it, and Thousand Fist Blows (not in Canary) from its TibiaWiki base power. Each harmony point gained or spent heals you a little; the numbers count it.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull, with each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), as a share of your health (half boxes, as the tested hunts: melee in full from at most 5 monsters). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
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
- **Hero Fortress with a pair of iron fists** (physical bond, attack 38), the same monk right after, level ~213 to 217, 15.8 minutes: 433 kills (Hero 180, Vicious Squire 153, Renegade Knight 60, Vile Grandmaster 36, Lich 4) = 1,648 an hour, **1.84M raw XP an hour** (exactly the kills times TibiaWiki's experience), 235k supplies (143 a kill against 234 with the sai) and 515k healing an hour; loot about 775k an hour at NPC prices. The model before calibration, at 215: 668 kills an hour and 163 gold of potions a kill. This hunt sets the pace and the supplies; the sai hunts check them (supplies a kill match; the model reads the earth bond a little milder than the hunts did).
- For comparison, in the same instance: a level 235 knight 1.70M raw XP an hour (1.96M with Blood Rage), a level 214 to 225 sorcerer about 1.9M, a level 211 to 227 paladin with diamond arrows about 1.98M (the other guides).

## Levels 50–100

Best safe XP: Cyclop Edron (198k). Best safe profit: Cyclop Edron (12k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (36%) | 198k | 60k | 55k | 5k | 2.2 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (61%) | 483k | 347k | 87k | 259k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (68%) | 461k | 236k | 161k | 75k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (55%) | 408k | 0 | 200k | -200k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (517%) | 546k | 338k | 1.57M | -1.23M | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -1.19M/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (100%) | 192k | 101k | 600k | -499k | 3.1 | **more than one potion a second: not huntable like this**; Vicious Squire 25%, Renegade Knight 23%, Vile Grandmaster 18% |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Stonerefiner (715k). Best safe profit: Stonerefiner (420k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (30%) | 715k | 513k | 93k | 420k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (39%) | 695k | 356k | 111k | 245k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (28%) | 428k | 0 | 89k | -89k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (25%) | 340k | 104k | 67k | 37k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (59%) | 1.53M | 808k | 282k | 526k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (276%) | 2.90M | 1.79M | 1.00M | 791k | 4.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

No numbers here: Gazer Spectre.

## Levels 150–200

Best safe XP: Ravenous Lava Lurker (2.14M). Best safe profit: Hero Fortress (673k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (29%) | 2.14M | 0 | 411k | -411k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -47k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (40%) | 1.72M | 906k | 233k | 673k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (29%) | 792k | 406k | 103k | 303k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (21%) | 773k | 555k | 98k | 457k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (17%) | 386k | 118k | 64k | 53k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (44%) | 1.29M | 631k | 186k | 446k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (105%) | 2.22M | 1.66M | 550k | 1.11M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (152%) | 1.29M | 698k | 823k | -125k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |

No numbers here: Burster Spectre.

## Levels 200–250

Best safe XP: Hero Fortress (2.08M). Best safe profit: Hero Fortress (882k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (33%) | 2.08M | 1.09M | 213k | 882k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (22%) | 1.64M | 0 | 252k | -252k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -20k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (33%) | 1.39M | 678k | 167k | 511k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (15%) | 899k | 646k | 109k | 537k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (22%) | 894k | 458k | 107k | 351k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (12%) | 431k | 131k | 71k | 61k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (78%) | 2.42M | 1.81M | 472k | 1.34M | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (111%) | 1.49M | 803k | 724k | 79k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |

No numbers here: Burster Spectre.

## Levels 250–300

Best safe XP: Hero Fortress (2.10M). Best safe profit: Iksupan (1.33M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (26%) | 2.10M | 1.11M | 191k | 916k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 2.01M | 849k | 333k | 516k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | 2.00M | 1.56M | 231k | 1.33M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (26%) | 1.41M | 690k | 151k | 539k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | 899k | 646k | 109k | 537k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (18%) | 894k | 458k | 107k | 351k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (63%) | 2.55M | 1.91M | 431k | 1.48M | 3.1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (55%) | 2.51M | 1.63M | 536k | 1.10M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (75%) | 2.39M | 1.43M | 611k | 821k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (66%) | 2.01M | 1.28M | 350k | 932k | 1.7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (65%) | 1.55M | 523k | 527k | -4k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (73%) | 1.16M | 557k | 533k | 24k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (195%) | 4.82M | 1.93M | 2.24M | -317k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 4: -246k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (98%) | 4.20M | 2.08M | 937k | 1.14M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (81%) | 3.36M | 1.67M | 699k | 971k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (96%) | 2.82M | 1.72M | 987k | 729k | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (121%) | 2.07M | 1.05M | 1.48M | -427k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (114%) | 1.20M | 540k | 692k | -152k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (93%) | 114k | 58k | 878k | -820k | 2.0 | **more than one potion a second: not huntable like this**; Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; takes 43% of physical damage but 94% of earth: an earth-bond weapon fits better |

## Levels 300–350

Best safe XP: Asura Mirror (2.81M). Best safe profit: Iksupan (1.36M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 2.81M | 1.19M | 401k | 787k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (22%) | 2.16M | 1.14M | 177k | 962k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (29%) | 2.02M | 1.57M | 215k | 1.36M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | 1.41M | 690k | 149k | 540k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | 899k | 646k | 109k | 537k | 3.3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (68%) | 3.49M | 1.73M | 626k | 1.11M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (46%) | 2.64M | 1.72M | 496k | 1.22M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (52%) | 2.61M | 1.96M | 392k | 1.56M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (62%) | 2.53M | 1.52M | 574k | 944k | 2.4 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (55%) | 2.11M | 1.35M | 327k | 1.02M | 1.7 | Fury 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (71%) | 2.10M | 1.01M | 825k | 181k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (74%) | 1.65M | 892k | 607k | 285k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (54%) | 1.63M | 550k | 492k | 58k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (163%) | 5.04M | 2.01M | 2.17M | -154k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 4: -86k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (82%) | 4.41M | 2.18M | 870k | 1.31M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (87%) | 3.97M | 2.42M | 851k | 1.57M | 3.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (101%) | 2.17M | 1.10M | 1.40M | -302k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (96%) | 1.28M | 572k | 641k | -68k | 1.7 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (84%) | 38k | 19k | 342k | -323k | 2.4 | Gazer Spectre 43%, Ripper Spectre 27%, Arachnophobica 21%; takes 36% of physical damage but 96% of earth: an earth-bond weapon fits better; most profit one group at a time: -250k/h |

## Levels 350–400

Best safe XP: Asura Mirror (3.74M). Best safe profit: Iksupan (1.41M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 3.74M | 1.58M | 366k | 1.21M | 2.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (39%) | 2.74M | 1.78M | 461k | 1.32M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | 2.21M | 1.17M | 174k | 992k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (25%) | 2.07M | 1.61M | 203k | 1.41M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (19%) | 1.44M | 700k | 140k | 560k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | 906k | 651k | 102k | 549k | 3.3 | Stonerefiner 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (70%) | 4.56M | 2.26M | 791k | 1.46M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (75%) | 4.12M | 2.51M | 771k | 1.74M | 3.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (58%) | 3.64M | 1.80M | 582k | 1.22M | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (45%) | 2.68M | 2.01M | 360k | 1.65M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (53%) | 2.64M | 1.58M | 537k | 1.04M | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (61%) | 2.19M | 1.05M | 752k | 297k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (48%) | 2.16M | 1.38M | 293k | 1.09M | 1.7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (64%) | 1.74M | 937k | 553k | 384k | 2.9 | Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (47%) | 1.73M | 582k | 465k | 116k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (72%) | 127k | 64k | 496k | -432k | 2.4 | Gazer Spectre 43%, Ripper Spectre 27%, Arachnophobica 21%; takes 36% of physical damage but 96% of earth: an earth-bond weapon fits better; most profit one group at a time: -277k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (140%) | 5.24M | 2.09M | 2.09M | 9k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 4: 73k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (91%) | 2.67M | 1.20M | 955k | 241k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (87%) | 2.26M | 1.14M | 1.32M | -179k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better |

## Levels 400–450

Best safe XP: Asura Mirror (4.24M). Best safe profit: Were Lions (1.80M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 4.24M | 1.79M | 372k | 1.42M | 3.5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 1.51M | 914k | 387k | 526k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (62%) | 4.84M | 2.40M | 758k | 1.64M | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (69%) | 4.33M | 2.64M | 882k | 1.75M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.91M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (74%) | 4.33M | 2.68M | 572k | 2.11M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (73%) | 4.28M | 2.04M | 807k | 1.23M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (70%) | 4.22M | 2.12M | 797k | 1.32M | 4.3 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (51%) | 3.84M | 1.90M | 560k | 1.34M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (58%) | 3.40M | 2.06M | 749k | 1.31M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (68%) | 2.49M | 1.39M | 844k | 545k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (57%) | 2.04M | 1.39M | 681k | 713k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (66%) | 1.77M | 1.02M | 585k | 433k | 1.5 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (57%) | 1.45M | 873k | 479k | 394k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (59%) | 1.15M | 755k | 509k | 246k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (88%) | 3.79M | 2.25M | 1.06M | 1.19M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (105%) | 3.13M | 1.79M | 1.81M | -26k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (81%) | 3.01M | 1.85M | 945k | 909k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Asura Mirror (4.42M). Best safe profit: Were Lions (1.89M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 4.42M | 1.87M | 360k | 1.51M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 1.57M | 949k | 367k | 581k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (62%) | 5.59M | 2.77M | 897k | 1.87M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (63%) | 4.50M | 2.26M | 804k | 1.45M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (61%) | 4.49M | 2.73M | 812k | 1.92M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.06M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (65%) | 4.41M | 2.10M | 741k | 1.36M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (66%) | 4.35M | 2.69M | 527k | 2.16M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (51%) | 4.29M | 2.13M | 567k | 1.56M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (78%) | 3.94M | 2.34M | 1.00M | 1.33M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (52%) | 3.51M | 2.12M | 685k | 1.43M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (73%) | 3.10M | 1.91M | 881k | 1.03M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (61%) | 2.55M | 1.42M | 777k | 648k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (51%) | 2.10M | 1.44M | 643k | 792k | 2.3 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (58%) | 1.83M | 1.05M | 533k | 522k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (51%) | 1.52M | 917k | 459k | 457k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (52%) | 1.19M | 782k | 483k | 299k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (93%) | 3.26M | 1.86M | 1.75M | 110k | 3.3 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Asura Mirror (4.49M). Best safe profit: Were Lions (1.95M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 4.49M | 1.90M | 334k | 1.56M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (34%) | 3.34M | 2.17M | 418k | 1.75M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 2.50M | 1.51M | 499k | 1.01M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (40%) | 1.41M | 965k | 413k | 552k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (56%) | 5.73M | 2.84M | 819k | 2.02M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (55%) | 4.62M | 2.81M | 738k | 2.08M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.17M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (57%) | 4.60M | 2.31M | 731k | 1.58M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (58%) | 4.56M | 2.17M | 676k | 1.50M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (59%) | 4.41M | 2.73M | 490k | 2.24M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (71%) | 4.05M | 2.40M | 934k | 1.47M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (55%) | 3.97M | 2.40M | 786k | 1.62M | 4.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (65%) | 3.21M | 1.98M | 820k | 1.16M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (55%) | 2.64M | 1.47M | 714k | 760k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (56%) | 2.32M | 1.40M | 617k | 782k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (53%) | 1.91M | 1.10M | 505k | 593k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (47%) | 1.26M | 823k | 464k | 360k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (88%) | 3.45M | 1.97M | 1.78M | 196k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 250k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Asura Mirror (4.58M). Best safe profit: Were Lions (2.05M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (33%) | 4.58M | 1.93M | 315k | 1.62M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (37%) | 4.18M | 2.08M | 475k | 1.60M | 2.9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | 2.58M | 1.56M | 480k | 1.08M | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (37%) | 1.46M | 999k | 395k | 604k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (51%) | 5.89M | 2.91M | 746k | 2.17M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | 4.73M | 2.38M | 665k | 1.71M | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (50%) | 4.71M | 2.87M | 669k | 2.20M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.26M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (53%) | 4.66M | 2.22M | 640k | 1.58M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (54%) | 4.59M | 2.84M | 458k | 2.38M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (64%) | 4.19M | 2.49M | 879k | 1.61M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (50%) | 4.10M | 2.48M | 728k | 1.75M | 4.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (55%) | 3.70M | 2.06M | 754k | 1.31M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (80%) | 3.57M | 2.04M | 1.71M | 331k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 385k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (59%) | 3.31M | 2.04M | 758k | 1.28M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (58%) | 3.15M | 1.81M | 906k | 906k | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (51%) | 2.40M | 1.45M | 592k | 855k | 1.9 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (43%) | 1.30M | 849k | 442k | 408k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (5.29M). Best safe profit: Were Lions (2.13M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.29M | 2.62M | 542k | 2.07M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (30%) | 4.69M | 1.98M | 297k | 1.69M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 4.67M | 2.32M | 479k | 1.84M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (39%) | 3.82M | 2.31M | 567k | 1.74M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 3.65M | 2.22M | 593k | 1.63M | 3.3 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 3.44M | 1.72M | 549k | 1.17M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 3.14M | 1.90M | 439k | 1.46M | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 2.34M | 1.59M | 564k | 1.03M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (38%) | 1.67M | 1.01M | 396k | 613k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 1.33M | 872k | 420k | 452k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (49%) | 4.83M | 2.30M | 613k | 1.69M | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | 4.64M | 2.87M | 425k | 2.44M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (59%) | 4.28M | 2.54M | 807k | 1.73M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (51%) | 3.78M | 2.11M | 681k | 1.43M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (73%) | 3.71M | 2.12M | 1.65M | 469k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 522k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (55%) | 3.42M | 2.10M | 699k | 1.40M | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (54%) | 3.24M | 1.86M | 844k | 1.02M | 2.2 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (5.46M). Best safe profit: Were Lions (2.18M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (38%) | 5.46M | 2.70M | 522k | 2.18M | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (28%) | 4.81M | 2.03M | 279k | 1.75M | 4.3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (36%) | 4.78M | 2.37M | 456k | 1.92M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 4.54M | 2.17M | 540k | 1.63M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (36%) | 3.91M | 2.37M | 540k | 1.83M | 3.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (37%) | 3.51M | 1.76M | 522k | 1.24M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | 3.30M | 1.99M | 422k | 1.57M | 2.3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (35%) | 2.39M | 1.63M | 538k | 1.09M | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 2.11M | 1.22M | 443k | 774k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 1.76M | 980k | 376k | 603k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | 1.73M | 1.05M | 380k | 665k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (36%) | 1.37M | 901k | 402k | 499k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (76%) | 6.23M | 2.49M | 1.64M | 852k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 912k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (46%) | 4.66M | 2.88M | 396k | 2.49M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (54%) | 4.41M | 2.61M | 747k | 1.87M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (68%) | 3.83M | 2.19M | 1.58M | 605k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 658k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (58%) | 3.65M | 2.24M | 729k | 1.51M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Winter Court (6.33M). Best safe profit: Prison -3 (2.56M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 6.33M | 3.14M | 595k | 2.54M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 5.08M | 3.09M | 577k | 2.51M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.56M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | 5.05M | 1.70M | 578k | 1.12M | 2.9 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 4.97M | 2.50M | 534k | 1.96M | 4.3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (33%) | 4.87M | 2.42M | 435k | 1.98M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (36%) | 4.63M | 2.21M | 518k | 1.69M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | 4.45M | 2.69M | 575k | 2.12M | 4.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 3.57M | 2.44M | 592k | 1.84M | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 3.52M | 2.12M | 419k | 1.70M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 2.96M | 1.65M | 577k | 1.07M | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 2.61M | 1.57M | 524k | 1.05M | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 2.17M | 1.25M | 427k | 823k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 1.41M | 927k | 387k | 539k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (70%) | 6.41M | 2.56M | 1.58M | 977k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.04M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (51%) | 4.50M | 2.67M | 691k | 1.98M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (63%) | 3.94M | 2.25M | 1.52M | 729k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 781k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (54%) | 3.71M | 2.28M | 668k | 1.62M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Winter Court (6.47M). Best safe profit: Prison -3 (2.67M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (38%) | 6.47M | 3.20M | 566k | 2.64M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 5.32M | 2.67M | 555k | 2.11M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (37%) | 5.22M | 3.18M | 551k | 2.63M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.67M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 5.17M | 2.46M | 540k | 1.92M | 3.8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (36%) | 5.09M | 1.71M | 549k | 1.17M | 2.9 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (31%) | 4.96M | 2.46M | 412k | 2.05M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (37%) | 4.53M | 2.74M | 548k | 2.19M | 4.4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 4.07M | 2.27M | 589k | 1.68M | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | 3.61M | 2.46M | 564k | 1.90M | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | 3.61M | 2.18M | 403k | 1.77M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (39%) | 3.26M | 1.96M | 489k | 1.47M | 2.2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | 2.46M | 1.61M | 617k | 994k | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 2.23M | 1.28M | 409k | 873k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (66%) | 6.45M | 2.58M | 1.42M | 1.16M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (47%) | 4.66M | 2.76M | 636k | 2.12M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (59%) | 4.05M | 2.31M | 1.45M | 861k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit with pulls of up to 3: 913k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (50%) | 3.82M | 2.35M | 610k | 1.74M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Winter Court (6.58M). Best safe profit: Prison -3 (2.74M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (35%) | 6.58M | 3.26M | 537k | 2.72M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | 5.54M | 2.64M | 543k | 2.10M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | 5.47M | 2.75M | 532k | 2.21M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (40%) | 5.39M | 1.82M | 542k | 1.28M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (62%) | 6.67M | 2.66M | 1.43M | 1.24M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.30M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (66%) | 3.43M | 553k | 1.35M | -793k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -248k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (104%) | 6.11M | 3.73M | 2.18M | 1.56M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (123%) | 5.74M | 3.64M | 3.42M | 220k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 3: 240k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (145%) | 5.68M | 3.03M | 4.68M | -1.65M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.04M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (143%) | 5.50M | 3.72M | 3.60M | 125k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 3: 227k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (147%) | 5.28M | 4.20M | 4.43M | -227k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: -12k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (106%) | 4.48M | 2.61M | 2.49M | 124k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (104%) | 3.48M | 1.77M | 3.03M | -1.26M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -521k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (112%) | 2.26M | 1.43M | 1.90M | -474k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (122%) | 2.19M | 1.21M | 4.01M | -2.80M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.47M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Winter Court (6.70M). Best safe profit: Prison -3 (2.83M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (33%) | 6.70M | 3.31M | 511k | 2.80M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (38%) | 5.66M | 2.70M | 535k | 2.16M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (38%) | 5.57M | 1.88M | 524k | 1.35M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (58%) | 6.79M | 2.71M | 1.28M | 1.43M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (52%) | 6.21M | 3.68M | 565k | 3.12M | 3.7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (62%) | 3.54M | 571k | 1.30M | -731k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -218k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (98%) | 6.24M | 3.81M | 2.10M | 1.71M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (116%) | 5.89M | 3.74M | 3.35M | 384k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (137%) | 5.83M | 3.11M | 4.59M | -1.48M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -950k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (135%) | 5.65M | 3.82M | 3.53M | 293k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 3: 391k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (139%) | 5.43M | 4.32M | 4.36M | -42k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 162k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (100%) | 4.59M | 2.68M | 2.42M | 255k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (98%) | 3.59M | 1.82M | 2.97M | -1.15M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -442k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (106%) | 2.34M | 1.47M | 1.85M | -382k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (115%) | 2.25M | 1.24M | 3.94M | -2.70M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.40M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Winter Court (7.08M). Best safe profit: Prison -3 (3.00M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (31%) | 7.08M | 3.50M | 513k | 2.99M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (35%) | 6.02M | 2.87M | 517k | 2.35M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | 5.89M | 2.95M | 509k | 2.45M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (35%) | 5.77M | 1.95M | 520k | 1.43M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (55%) | 7.17M | 2.86M | 1.33M | 1.54M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.60M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (59%) | 3.65M | 589k | 1.24M | -655k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -188k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (92%) | 6.51M | 3.98M | 2.08M | 1.90M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (109%) | 6.14M | 3.90M | 3.33M | 572k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (129%) | 6.07M | 3.23M | 4.58M | -1.35M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -867k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (127%) | 5.87M | 3.97M | 3.49M | 477k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 3: 571k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (131%) | 5.63M | 4.48M | 4.31M | 173k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 363k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (95%) | 4.76M | 2.78M | 2.39M | 386k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (92%) | 3.71M | 1.88M | 2.93M | -1.04M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -365k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (100%) | 2.41M | 1.52M | 1.81M | -287k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (109%) | 2.33M | 1.29M | 3.91M | -2.62M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.34M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Winter Court (7.24M). Best safe profit: Winter Court (3.09M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | 7.24M | 3.58M | 494k | 3.09M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (34%) | 6.16M | 2.94M | 502k | 2.43M | 4.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (34%) | 5.96M | 2.01M | 505k | 1.50M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (32%) | 5.95M | 2.99M | 489k | 2.50M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (52%) | 7.31M | 2.92M | 1.26M | 1.66M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.72M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (56%) | 3.76M | 607k | 1.21M | -601k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -164k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (87%) | 6.67M | 4.08M | 2.02M | 2.05M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (104%) | 6.29M | 3.99M | 3.26M | 727k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (122%) | 6.20M | 3.30M | 4.50M | -1.19M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -793k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (121%) | 6.01M | 4.07M | 3.43M | 635k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 3: 725k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (124%) | 5.79M | 4.61M | 4.26M | 348k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 526k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (90%) | 4.89M | 2.85M | 2.34M | 507k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (87%) | 3.82M | 1.94M | 2.88M | -941k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -291k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (95%) | 2.49M | 1.57M | 1.77M | -204k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (103%) | 2.40M | 1.32M | 3.85M | -2.53M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.27M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Winter Court (7.33M). Best safe profit: Prison -3 (3.16M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 7.33M | 3.63M | 471k | 3.16M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (32%) | 6.28M | 2.99M | 495k | 2.50M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (32%) | 6.11M | 2.06M | 489k | 1.57M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 6.09M | 3.51M | 701k | 2.81M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (49%) | 7.43M | 2.97M | 1.18M | 1.79M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.84M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (53%) | 3.85M | 620k | 1.15M | -526k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -137k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (83%) | 6.81M | 4.16M | 1.95M | 2.21M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (98%) | 6.43M | 4.08M | 3.19M | 892k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (116%) | 6.36M | 3.39M | 4.42M | -1.03M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -697k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (115%) | 6.18M | 4.18M | 3.37M | 803k | 4.2 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 3: 889k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (118%) | 5.96M | 4.74M | 4.21M | 533k | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 700k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (85%) | 5.02M | 2.92M | 2.29M | 637k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (83%) | 3.93M | 1.99M | 2.83M | -832k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -213k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (90%) | 2.56M | 1.61M | 1.72M | -106k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (98%) | 2.46M | 1.36M | 3.79M | -2.43M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -1.21M/h |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Gazer Spectre** (from level 50): no numbers below level 150: below it the typical monk can't kill its monsters: they take 15% of physical damage.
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
