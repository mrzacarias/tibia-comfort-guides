# King Aslan instanced hunts: knight (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo knight makes in each one, 50 levels at a time, with the same model as the [public knight guides](../README.md), calibrated on one tested hunt (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical knight handles safely: 50: 459k (Stonerefiner); 100: 1.38M (Ravenous Lava Lurker); 150: 1.61M (Hero Fortress); 200: 1.80M (Hero Fortress); 250: 2.88M (Asura Mirror); 300: 3.35M (Asura Mirror); 400: 4.10M (Winter Court); 500: 5.87M (Winter Court); 600: 6.12M (Winter Court); 800: 7.03M (Nagas); 1000: 7.73M (Nagas).
- **Danger:** some instances hit harder than the typical knight of their bracket can take. They stay in the tables, marked **Hard** or **Deadly**: a stronger set, protection imbuements, more levels or a team make them work.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: `exori gran` > `exori scu` > `exori mas`. Below level 90 (no `exori gran` yet) `exori` takes its turns. In a tested A/B at level 300 (Hero instance), `exori mas` in the third slot killed 11% faster than `exori min`.
  - One monster: `exori ico scu` > `exori gran ico`.
  - Healing: `exura ico` at 90% health, `exura gran ico` at 70%, great health potion at 50%, great mana potion at 60% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Blood Rage (`utito tempo`) is not in the numbers.** In the tested Hero hunt it gave about **15% more kills and raw XP** and **about 25% more profit** (fights end sooner, so fewer spells and mana potions per kill), but **about 50% more healing**: you take 15% more damage. Turn it on while the healing is comfortable; switch to Protector (`utamo tempo`) when a box goes wrong.
- **Two-handed sword after Combat Mastery (about level 300, 250 Wheel points in its quarter).** Combat Mastery adds 1% damage per 14% of the target's missing health (12% and 10% at stages 2 and 3), **doubled with a two-handed weapon**: about +7% over a kill instead of +3.6% at stage 1, +10% instead of +5% at stage 3. Two-handed swords also hit harder. You give up the shield's side: Combat Mastery's damage reduction at low health (doubled with a shield), Battle Healing (tripled with a shield), and Shield Slam (`exori scu`) and Shield Bash (`exori ico scu`), which need a shield. Macro then: `exori gran` > `exori` > `exori mas` on two or more, `exori gran ico` > `exori ico` on one. Below Combat Mastery the shield is the safer pick. **The numbers keep the one-handed sword and shield** (all tested hunts used them).
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 2.4 times slower than a tested knight at level 235 (sword 91) and 2.9 times slower at level 300 (sword 97; Blood Rage taken out), with the macro casting every 2 seconds, area looting, a dense private instance. The guide uses the average of the two, 2.6: kills, XP, loot and supplies per hour are 2.6 times the model's, as far as the respawn allows, so the numbers read a bit high near 235 and a bit low near 300. Supplies per kill are cut to 92%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is the public guides' typical knight: their gear and skill path below level 500, a bought level 500+ knight with an elemental sword matched to the monsters from 500. Kit: no imbuements in the numbers (as the tested hunts). A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP. Wheel of Destiny: Groundshaker augment (`exori mas` cooldown 8 to 6 seconds) from 100, Combat Mastery from 300.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) on the 90th-percentile pull: each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura ico`) cast once a second; potions aren't counted, so they're extra margin. Where a third or more of the monsters paralyze you (asuras, furies and more), Danger takes the worst pull instead, one more monster joining it and no heal in between: paralyzed, you can't step back or out of the beams. It's a share of your health. **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical knight has none of the late-game defences (Wheel of Destiny defence perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit: a level 235 knight hunted the Hero instance, suggested from level 50. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level 235, sword 91, 10 minutes, December 2026: 256 kills (Hero 98, Vicious Squire 95, Renegade Knight 37, Vile Grandmaster 24, Lich 2) = 1,526 an hour, **1.70M raw XP an hour** (the Hunt Analyser's raw XP is exactly the kills times TibiaWiki's experience), 234k supplies and 288k healing an hour; the loot was worth 124k at NPC prices in those 10 minutes (about 740k an hour; the Hunt Analyser said 800k with its own prices). The model before calibration, at 235: 668 kills, 728k raw XP, 110k supplies an hour. This hunt sets the level-235 point of the pace; the instance's level bracket (0–150) didn't stop a level 235 knight.
- **Hero Fortress with Blood Rage** (`utito tempo`), the same knight right after, 10 minutes: 305 kills = 1,760 an hour, **1.96M raw XP an hour**, 208k supplies and 433k healing an hour; the loot was worth 147k at NPC prices (about 845k an hour, profit about 640k against 510k without the stance). Raw XP per point of healing: 4.5, against 6.0 without it.
- **Hero Fortress at level 300** (sword 97, Combat Mastery and the Groundshaker augment, Blood Rage on), December 9, an A/B on the third slot (first two `exori gran` > `exori`): with `exori min`, 5.4 minutes, 180 kills = 2,019 an hour, **2.24M raw XP an hour**, 118 supplies a kill; with `exori mas`, 6.6 minutes, 246 kills = 2,236 an hour, **2.48M raw XP an hour**, 278k supplies (124 a kill) and 588k healing an hour. The model before calibration, at 300: 679 kills an hour and 161 gold of supplies a kill. Without Blood Rage (the 235 pair above: kills / 1.15, supplies a kill x 1.30) this hunt sets the level-300 point.

## Levels 50–100

Best safe XP: Stonerefiner (459k). Best safe profit: Stonerefiner (216k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (36%) | 459k | 330k | 113k | 216k | 3.3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (27%) | 429k | 0 | 129k | -129k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (23%) | 240k | 73k | 85k | -12k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (68%) | 638k | 336k | 340k | -4k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (75%) | 461k | 236k | 167k | 69k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (380%) | 1.13M | 699k | 1.01M | -315k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -278k/h |

No numbers here: Gazer Spectre.

## Levels 100–150

Best safe XP: Ravenous Lava Lurker (1.38M). Best safe profit: Hero Fortress (392k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (19%) | 1.38M | 0 | 508k | -508k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -99k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (38%) | 1.37M | 721k | 329k | 392k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (15%) | 625k | 449k | 132k | 317k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (35%) | 594k | 304k | 186k | 119k | 3.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (9%) | 301k | 92k | 98k | -6k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (183%) | 2.13M | 1.32M | 1.01M | 306k | 4.3 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

No numbers here: Gazer Spectre.

## Levels 150–200

Best safe XP: Hero Fortress (1.61M). Best safe profit: Hero Fortress (548k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (23%) | 1.61M | 851k | 303k | 548k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (26%) | 1.10M | 536k | 258k | 278k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (27%) | 704k | 360k | 156k | 204k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | 702k | 505k | 132k | 373k | 3.3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (11%) | 487k | 0 | 116k | -116k | 1.9 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -57k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (5%) | 340k | 104k | 99k | 5k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (60%) | 1.74M | 1.30M | 668k | 633k | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (87%) | 997k | 538k | 940k | -402k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -229k/h |

No numbers here: Burster Spectre.

## Levels 200–250

Best safe XP: Hero Fortress (1.80M). Best safe profit: Hero Fortress (658k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (16%) | 1.80M | 950k | 292k | 658k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (19%) | 1.23M | 600k | 259k | 341k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (6%) | 844k | 607k | 129k | 478k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (20%) | 819k | 419k | 150k | 269k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (8%) | 552k | 0 | 105k | -105k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -48k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (3%) | 393k | 120k | 97k | 23k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Hard (44%) | 1.96M | 1.47M | 636k | 834k | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (64%) | 1.16M | 625k | 916k | -291k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -156k/h |

No numbers here: Burster Spectre.

## Levels 250–300

Best safe XP: Asura Mirror (2.88M). Best safe profit: Iksupan (1.00M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | 2.88M | 1.20M | 582k | 617k | 2.9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (35%) | 2.06M | 1.54M | 608k | 932k | 3.1 | Werelion 51%, Werelioness 49% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | 1.84M | 969k | 278k | 691k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (38%) | 1.76M | 1.06M | 778k | 279k | 2.2 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (16%) | 1.71M | 1.33M | 330k | 1.00M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (37%) | 1.41M | 475k | 585k | -111k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (15%) | 1.25M | 611k | 248k | 363k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (37%) | 1.10M | 716k | 338k | 378k | 1.6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (79%) | 3.40M | 2.10M | 1.01M | 1.09M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (58%) | 3.32M | 1.64M | 1.20M | 448k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | 3.24M | 1.97M | 1.24M | 732k | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 808k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (47%) | 2.63M | 1.31M | 956k | 350k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (77%) | 1.88M | 843k | 1.31M | -462k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -220k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (52%) | 1.82M | 874k | 1.20M | -322k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit one group at a time: -84k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (51%) | 1.79M | 1.14M | 433k | 708k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (75%) | 1.58M | 801k | 1.77M | -971k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -458k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (51%) | 1.23M | 663k | 898k | -235k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -120k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (54%) | 73k | 37k | 1.13M | -1.09M | 2.0 | **more than one potion a second: not huntable like this**; Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; takes 43% of physical damage: an elemental weapon helps; most profit with pulls of up to 2: -1.05M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (122%) | 4.43M | 1.77M | 2.26M | -488k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -372k/h |

## Levels 300–350

Best safe XP: Asura Mirror (3.35M). Best safe profit: Iksupan (1.09M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (40%) | 3.35M | 1.39M | 576k | 819k | 3.4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (39%) | 2.88M | 1.43M | 913k | 515k | 2.9 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (40%) | 2.22M | 1.44M | 723k | 722k | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (29%) | 2.17M | 1.63M | 563k | 1.06M | 3.1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (36%) | 2.05M | 1.23M | 801k | 425k | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | 1.96M | 1.03M | 261k | 771k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (13%) | 1.79M | 1.39M | 309k | 1.09M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (31%) | 1.57M | 529k | 562k | -33k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (12%) | 1.29M | 628k | 229k | 399k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (36%) | 1.18M | 565k | 562k | 3k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (67%) | 3.69M | 2.24M | 1.35M | 899k | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.04M/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (48%) | 3.64M | 1.80M | 1.15M | 650k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (65%) | 3.57M | 2.21M | 943k | 1.26M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (64%) | 2.10M | 940k | 1.28M | -337k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -144k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (43%) | 1.92M | 1.23M | 402k | 826k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (62%) | 1.75M | 886k | 1.73M | -844k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -387k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (42%) | 1.38M | 743k | 873k | -130k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -53k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (53%) | 83k | 41k | 729k | -688k | 2.8 | Gazer Spectre 42%, Ripper Spectre 26%, Arachnophobica 20%; takes 33% of physical damage: an elemental weapon helps; most profit one group at a time: -262k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (101%) | 4.82M | 1.93M | 2.19M | -267k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -206k/h |

## Levels 350–400

Best safe XP: Winter Court (3.85M). Best safe profit: Were Lions (1.27M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | 3.85M | 1.91M | 1.13M | 776k | 4.3 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | 3.68M | 1.53M | 574k | 959k | 4.1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (38%) | 3.40M | 1.69M | 1.00M | 689k | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (36%) | 2.69M | 905k | 1.05M | -148k | 2.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit one group at a time: 17k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Safe (39%) | 2.47M | 1.85M | 584k | 1.27M | 3.5 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (35%) | 2.42M | 1.57M | 719k | 856k | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (30%) | 2.23M | 1.34M | 800k | 537k | 2.4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Safe (37%) | 2.18M | 1.04M | 1.15M | -104k | 2.0 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit one group at a time: 61k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (37%) | 2.14M | 1.36M | 415k | 949k | 1.7 | Fury 100% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (9%) | 2.11M | 1.11M | 264k | 851k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (11%) | 1.99M | 1.55M | 315k | 1.23M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Safe (36%) | 1.49M | 803k | 867k | -63k | 2.9 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -9k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (10%) | 1.42M | 690k | 230k | 460k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Safe (36%) | 79k | 41k | 363k | -323k | 2.0 | Gazer Spectre 47%, Ripper Spectre 26%, Arachnophobica 20%; takes 36% of physical damage: an elemental weapon helps |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (57%) | 3.98M | 2.42M | 1.35M | 1.07M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.20M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | 3.89M | 2.41M | 950k | 1.46M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (55%) | 2.24M | 1.01M | 1.27M | -263k | 2.6 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -97k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Hard (53%) | 1.89M | 956k | 1.74M | -781k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -343k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (86%) | 5.16M | 2.06M | 2.17M | -113k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -89k/h |

## Levels 400–450

Best safe XP: Winter Court (4.10M). Best safe profit: Were Lions (1.37M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | 4.10M | 2.03M | 1.13M | 902k | 4.4 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (36%) | 3.92M | 1.63M | 561k | 1.07M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | 3.20M | 1.53M | 1.08M | 448k | 3.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (36%) | 3.05M | 1.53M | 934k | 599k | 3.5 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (40%) | 2.52M | 1.52M | 856k | 668k | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (38%) | 2.45M | 1.67M | 1.27M | 402k | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (40%) | 2.43M | 1.36M | 1.19M | 170k | 2.2 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit one group at a time: 209k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (39%) | 1.72M | 989k | 708k | 280k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (33%) | 1.41M | 847k | 598k | 249k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 1.12M | 737k | 651k | 85k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (75%) | 5.39M | 2.15M | 2.15M | 3k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (50%) | 4.11M | 2.50M | 1.31M | 1.19M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.32M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (49%) | 3.95M | 2.44M | 907k | 1.54M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (54%) | 3.83M | 2.27M | 1.29M | 982k | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (51%) | 2.85M | 1.72M | 1.07M | 656k | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (65%) | 2.56M | 1.46M | 2.14M | -682k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: -300k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (49%) | 2.54M | 1.56M | 1.30M | 263k | 3.1 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Winter Court (5.08M). Best safe profit: Were Hyenas (1.46M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | 5.08M | 2.51M | 1.31M | 1.21M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | 4.10M | 2.50M | 1.14M | 1.36M | 4.0 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.42M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (32%) | 4.01M | 1.67M | 533k | 1.14M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (40%) | 3.93M | 1.97M | 1.14M | 838k | 4.8 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (39%) | 3.69M | 1.76M | 1.17M | 587k | 3.8 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Safe (29%) | 3.66M | 1.82M | 947k | 870k | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | 2.90M | 1.62M | 1.36M | 261k | 2.8 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (36%) | 2.63M | 1.59M | 838k | 749k | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (34%) | 2.53M | 1.73M | 1.24M | 488k | 3.1 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | 2.31M | 1.39M | 1.08M | 312k | 2.2 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (40%) | 2.08M | 1.36M | 1.34M | 26k | 2.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit one group at a time: 134k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (34%) | 1.80M | 1.03M | 693k | 341k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (40%) | 1.77M | 1.09M | 798k | 290k | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (67%) | 5.48M | 2.19M | 2.09M | 103k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (47%) | 3.96M | 2.35M | 1.26M | 1.09M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (45%) | 2.95M | 1.79M | 1.04M | 744k | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (57%) | 2.69M | 1.54M | 2.12M | -589k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: -247k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Winter Court (5.87M). Best safe profit: Were Hyenas (1.97M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (31%) | 5.87M | 2.91M | 1.08M | 1.83M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (35%) | 4.77M | 2.90M | 1.04M | 1.86M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.91M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (32%) | 4.73M | 2.37M | 978k | 1.40M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (33%) | 4.54M | 2.16M | 1.04M | 1.12M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (39%) | 4.52M | 2.68M | 1.10M | 1.58M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (25%) | 4.43M | 1.85M | 412k | 1.44M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (36%) | 4.34M | 2.68M | 709k | 1.97M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | 4.13M | 2.38M | 1.42M | 958k | 2.8 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (33%) | 3.57M | 1.99M | 1.26M | 735k | 3.1 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (35%) | 3.41M | 2.06M | 879k | 1.18M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (40%) | 3.28M | 2.02M | 1.13M | 887k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (31%) | 3.15M | 2.15M | 1.08M | 1.07M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (27%) | 3.10M | 1.87M | 706k | 1.17M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (37%) | 3.05M | 2.00M | 1.50M | 497k | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | 2.86M | 1.73M | 992k | 734k | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (37%) | 2.73M | 1.56M | 1.45M | 103k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (54%) | 6.18M | 2.47M | 1.77M | 702k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Winter Court (5.99M). Best safe profit: Were Hyenas (2.04M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | 5.99M | 2.96M | 1.05M | 1.92M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (31%) | 4.89M | 2.98M | 1.02M | 1.96M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.01M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (29%) | 4.86M | 2.44M | 955k | 1.48M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (30%) | 4.67M | 2.23M | 1.02M | 1.20M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (35%) | 4.63M | 2.75M | 1.08M | 1.67M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (23%) | 4.57M | 1.90M | 393k | 1.51M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (38%) | 4.44M | 2.56M | 1.46M | 1.10M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (33%) | 4.39M | 2.72M | 680k | 2.04M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (38%) | 3.79M | 2.11M | 1.29M | 826k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (32%) | 3.49M | 2.11M | 857k | 1.25M | 3.4 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (38%) | 3.37M | 1.93M | 1.74M | 189k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: 231k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (36%) | 3.35M | 2.06M | 1.10M | 959k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (28%) | 3.24M | 2.21M | 1.06M | 1.15M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (24%) | 3.20M | 1.93M | 690k | 1.24M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (34%) | 3.12M | 2.05M | 1.47M | 573k | 3.2 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (33%) | 2.94M | 1.77M | 972k | 801k | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (49%) | 6.42M | 2.56M | 1.76M | 802k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Winter Court (6.12M). Best safe profit: Were Hyenas (2.12M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (25%) | 6.12M | 3.03M | 1.02M | 2.01M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (29%) | 5.05M | 3.07M | 999k | 2.07M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.12M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (26%) | 4.96M | 2.49M | 931k | 1.56M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (28%) | 4.78M | 2.28M | 1.00M | 1.27M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (32%) | 4.75M | 2.82M | 1.06M | 1.76M | 3.3 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (21%) | 4.57M | 1.90M | 368k | 1.54M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (28%) | 4.56M | 1.54M | 1.08M | 457k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (35%) | 4.56M | 2.63M | 1.44M | 1.19M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (38%) | 4.27M | 2.58M | 995k | 1.58M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (35%) | 3.89M | 2.17M | 1.27M | 904k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (40%) | 3.56M | 2.03M | 1.78M | 258k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 3: 284k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (33%) | 3.46M | 2.13M | 1.09M | 1.04M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (38%) | 3.36M | 2.20M | 1.54M | 663k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (26%) | 3.32M | 2.27M | 1.04M | 1.23M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (22%) | 3.27M | 1.98M | 671k | 1.31M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (31%) | 3.03M | 1.83M | 957k | 870k | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (45%) | 6.49M | 2.59M | 1.72M | 875k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Winter Court (6.27M). Best safe profit: Were Hyenas (2.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (23%) | 6.27M | 3.11M | 992k | 2.11M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (40%) | 5.91M | 3.50M | 1.30M | 2.20M | 4.5 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (24%) | 5.08M | 2.55M | 907k | 1.64M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (26%) | 5.08M | 3.09M | 961k | 2.13M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.17M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (25%) | 4.90M | 2.34M | 981k | 1.35M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (32%) | 4.69M | 2.70M | 1.42M | 1.28M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (19%) | 4.66M | 1.94M | 347k | 1.59M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (26%) | 4.61M | 1.55M | 1.05M | 509k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (35%) | 4.40M | 2.66M | 977k | 1.68M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (32%) | 3.99M | 2.22M | 1.24M | 980k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (37%) | 3.68M | 2.10M | 1.76M | 347k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 3: 370k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (30%) | 3.52M | 2.17M | 1.06M | 1.11M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (35%) | 3.42M | 2.24M | 1.50M | 738k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (24%) | 3.42M | 2.33M | 1.02M | 1.32M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (20%) | 3.37M | 2.04M | 655k | 1.38M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (28%) | 3.12M | 1.88M | 938k | 942k | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (41%) | 6.58M | 2.63M | 1.67M | 956k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Nagas (6.75M). Best safe profit: True Asura (2.38M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (38%) | 6.75M | 2.70M | 1.65M | 1.04M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (21%) | 6.31M | 3.12M | 954k | 2.17M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (38%) | 6.20M | 3.68M | 1.30M | 2.38M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (24%) | 5.25M | 3.20M | 946k | 2.25M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.28M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (22%) | 5.17M | 2.60M | 882k | 1.71M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (24%) | 5.01M | 2.39M | 960k | 1.43M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (30%) | 4.83M | 2.78M | 1.40M | 1.38M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (24%) | 4.72M | 1.59M | 1.02M | 568k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (18%) | 4.70M | 1.96M | 342k | 1.62M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (33%) | 4.46M | 2.70M | 948k | 1.75M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (29%) | 4.09M | 2.28M | 1.22M | 1.06M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (34%) | 3.78M | 2.16M | 1.73M | 429k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (28%) | 3.64M | 2.24M | 1.05M | 1.19M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (33%) | 3.53M | 2.31M | 1.49M | 822k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (22%) | 3.48M | 2.37M | 989k | 1.38M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (19%) | 3.46M | 2.09M | 640k | 1.45M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (26%) | 3.21M | 1.94M | 922k | 1.01M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Nagas (6.89M). Best safe profit: True Asura (2.50M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (36%) | 6.89M | 2.75M | 1.63M | 1.13M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (20%) | 6.49M | 3.22M | 933k | 2.28M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (35%) | 6.38M | 3.78M | 1.28M | 2.50M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (23%) | 5.36M | 3.26M | 919k | 2.35M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.38M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (21%) | 5.28M | 2.65M | 858k | 1.79M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (22%) | 5.13M | 2.45M | 940k | 1.51M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (28%) | 4.97M | 2.86M | 1.38M | 1.48M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (22%) | 4.83M | 1.63M | 998k | 632k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (17%) | 4.83M | 2.01M | 333k | 1.68M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (30%) | 4.60M | 2.78M | 933k | 1.85M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (27%) | 4.17M | 2.33M | 1.20M | 1.13M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (32%) | 3.89M | 2.22M | 1.71M | 516k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (26%) | 3.70M | 2.28M | 1.02M | 1.26M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (20%) | 3.59M | 2.45M | 973k | 1.48M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (30%) | 3.59M | 2.35M | 1.46M | 895k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (18%) | 3.54M | 2.14M | 620k | 1.52M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (24%) | 3.30M | 1.99M | 902k | 1.08M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Nagas (7.03M). Best safe profit: True Asura (2.60M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (33%) | 7.03M | 2.81M | 1.59M | 1.21M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (19%) | 6.63M | 3.28M | 905k | 2.37M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (33%) | 6.49M | 3.85M | 1.24M | 2.60M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (23%) | 5.45M | 3.32M | 966k | 2.35M | 4.9 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.46M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (19%) | 5.42M | 2.72M | 837k | 1.89M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (39%) | 3.74M | 603k | 2.12M | -1.52M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -760k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (78%) | 6.18M | 3.93M | 4.15M | -221k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -9k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (61%) | 5.73M | 3.50M | 2.59M | 915k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (58%) | 4.43M | 2.58M | 2.68M | -105k | 4.0 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 5k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (75%) | 4.38M | 2.77M | 4.25M | -1.49M | 2.8 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -680k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (58%) | 3.96M | 2.01M | 3.31M | -1.30M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -585k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Hard (66%) | 2.84M | 1.56M | 3.98M | -2.42M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.34M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (88%) | 5.56M | 3.76M | 4.39M | -632k | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -176k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (104%) | 5.12M | 4.07M | 5.55M | -1.48M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -628k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (88%) | 5.06M | 2.70M | 5.43M | -2.74M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.29M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Nagas (7.13M). Best safe profit: True Asura (2.69M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (31%) | 7.13M | 2.85M | 1.56M | 1.29M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (17%) | 6.72M | 3.33M | 877k | 2.45M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (31%) | 6.59M | 3.91M | 1.22M | 2.69M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (20%) | 5.53M | 3.37M | 864k | 2.50M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.53M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (18%) | 5.51M | 2.76M | 813k | 1.95M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (36%) | 3.83M | 618k | 2.11M | -1.49M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -744k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (73%) | 6.29M | 3.99M | 4.10M | -107k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 62k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (57%) | 5.85M | 3.58M | 2.56M | 1.02M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (59%) | 5.53M | 3.22M | 3.39M | -164k | 5.5 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 67k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (71%) | 4.48M | 2.82M | 4.21M | -1.39M | 2.8 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -624k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (55%) | 4.08M | 2.07M | 3.30M | -1.24M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -535k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Hard (62%) | 2.90M | 1.60M | 3.95M | -2.35M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.29M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (83%) | 5.70M | 3.85M | 4.37M | -517k | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -105k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (97%) | 5.26M | 4.19M | 5.54M | -1.36M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -555k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (83%) | 5.19M | 2.76M | 5.40M | -2.64M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.23M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Nagas (7.53M). Best safe profit: True Asura (2.91M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (29%) | 7.53M | 3.01M | 1.57M | 1.43M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (16%) | 7.15M | 3.54M | 902k | 2.64M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (29%) | 7.00M | 4.15M | 1.24M | 2.91M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (19%) | 5.86M | 3.57M | 886k | 2.68M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (17%) | 5.79M | 2.91M | 827k | 2.08M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (34%) | 3.96M | 639k | 2.10M | -1.46M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -716k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (69%) | 6.58M | 4.18M | 4.12M | 56k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 158k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (54%) | 6.09M | 3.72M | 2.57M | 1.15M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Hard (78%) | 5.92M | 4.00M | 4.38M | -376k | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -18k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (56%) | 5.76M | 3.36M | 3.41M | -54k | 5.5 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 136k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (67%) | 4.66M | 2.94M | 4.25M | -1.31M | 2.8 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -571k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (51%) | 4.19M | 2.12M | 3.29M | -1.16M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -489k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Hard (58%) | 3.00M | 1.65M | 3.96M | -2.31M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.26M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (82%) | 5.69M | 3.04M | 5.86M | -2.82M | 3.5 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.17M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (92%) | 5.46M | 4.34M | 5.53M | -1.19M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -461k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Nagas (7.69M). Best safe profit: True Asura (3.01M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (28%) | 7.69M | 3.07M | 1.55M | 1.53M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (15%) | 7.27M | 3.60M | 875k | 2.72M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (27%) | 7.11M | 4.22M | 1.21M | 3.01M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (16%) | 5.95M | 2.99M | 809k | 2.18M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (18%) | 5.94M | 3.62M | 858k | 2.76M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (32%) | 4.06M | 655k | 2.08M | -1.43M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -689k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (65%) | 6.72M | 4.27M | 4.09M | 181k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 4: 251k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (51%) | 6.25M | 3.82M | 2.55M | 1.27M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Hard (74%) | 6.07M | 4.10M | 4.35M | -249k | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 60k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (53%) | 5.90M | 3.44M | 3.39M | 52k | 5.5 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 203k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Hard (78%) | 5.88M | 3.13M | 5.86M | -2.73M | 3.5 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.12M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (59%) | 4.99M | 2.53M | 3.94M | -1.41M | 3.0 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -440k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (63%) | 4.76M | 3.00M | 4.20M | -1.20M | 2.8 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -510k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Hard (55%) | 3.08M | 1.69M | 3.93M | -2.24M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.21M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (87%) | 5.59M | 4.45M | 5.50M | -1.05M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -382k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Nagas (7.73M). Best safe profit: True Asura (3.15M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (26%) | 7.73M | 3.09M | 1.50M | 1.59M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (15%) | 7.35M | 3.64M | 844k | 2.80M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (26%) | 7.32M | 4.34M | 1.19M | 3.15M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (17%) | 6.06M | 3.69M | 834k | 2.86M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (15%) | 6.02M | 3.02M | 781k | 2.24M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Safe (31%) | 4.15M | 669k | 2.06M | -1.39M | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -659k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (62%) | 6.88M | 4.37M | 4.06M | 308k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 4: 368k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (48%) | 6.39M | 3.90M | 2.52M | 1.38M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Hard (70%) | 6.22M | 4.20M | 4.32M | -119k | 4.8 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 139k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (50%) | 6.05M | 3.53M | 3.37M | 161k | 5.5 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 271k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Hard (74%) | 6.01M | 3.20M | 5.81M | -2.60M | 3.5 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.06M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Hard (56%) | 5.11M | 2.59M | 3.91M | -1.32M | 3.0 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -391k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Hard (60%) | 4.90M | 3.09M | 4.19M | -1.10M | 2.8 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -447k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Hard (52%) | 3.17M | 1.75M | 3.92M | -2.18M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -1.16M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (83%) | 5.76M | 4.58M | 5.50M | -916k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -306k/h |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Gazer Spectre** (from level 50): no numbers below level 250: below it the typical knight can't kill its monsters: they take 15% of physical damage.
- **Burster Spectre** (from level 150): no numbers below level 500, where the typical knight gets an elemental sword: below it the typical knight can't kill its monsters: they take 0% of physical damage.
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells (June 2026 values).
- Canary (open-source server): spawns, monster attacks and resistances.
- tibiamaps.io for the links.
