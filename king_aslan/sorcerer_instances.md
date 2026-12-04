# King Aslan instanced hunts: sorcerer (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo sorcerer makes in each one, 50 levels at a time, with the same model as the [public guides](../README.md), adapted to a sorcerer and calibrated on one tested hunt (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical sorcerer handles safely: 50: none safe; 100: none safe; 150: 303k (Cyclop Edron); 200: 572k (Ravenous Lava Lurker); 250: 621k (Ravenous Lava Lurker); 300: 679k (Ravenous Lava Lurker); 400: 1.03M (Ancient Scarab); 500: 2.39M (Hero Fortress); 600: 2.84M (Hero Fortress); 800: 2.97M (Hero Fortress); 1000: 3.24M (Hero Fortress).
- **Danger:** a sorcerer has about a third of a knight's health, so most instances are **Hard** (the worst round takes 40% to 80% of your health) or **Deadly** until level 300 or more. They stay in the tables: more levels, protection imbuements or a team make them easier. Danger is cautious for a sorcerer: the tested sorcerer hunted the Hero instance at levels 214 to 225, where it shows as Deadly (83%). 15.25's Mana Buffer (a hit that would kill you drains mana instead, 10 mana per point of damage) is a last save; the numbers don't count it.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Death Echo (`exevo mort ora`, from level 120) > Avalanche rune. Below 120, Avalanche alone.
  - Eight or more: Hell's Core (`exevo gran mas flam`) first. The numbers give it to the 8-monster pulls only.
  - One monster: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. A Hell's Core cast right after Death Echo does death damage.
  - Healing: `exura` at 90% health, `exura gran` at 70%, `exura vita` at 40%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. Avalanche runes count as supplies (64 gold each).
- **Staff and wand shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a sorcerer's supplies stay far below a knight's in the same instance.
- **Magic Shield (`utamo vita`) is not in the macro or the numbers.**
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the model killed 3.15 times slower than a tested sorcerer (two Hero hunts, levels 214 to 225, magic level 83; the macro casting every 2 seconds, area looting, a dense private instance), so kills, XP, loot and supplies per hour are 3.15 times the model's, as far as the respawn allows. The model's fights also last about twice as long per kill as the real ones, so it spent far more supplies per kill than the hunts (115 gold against 48): supplies are cut to 41%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical sorcerer: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 (energy, 18 mana a shot) and no imbuements (as the tested hunt): a Void imbuement's mana leech lowers the supplies. Spell damage uses Canary's formulas (King Aslan runs on Canary); Death Echo, too new for Canary, uses its TibiaWiki base power the same way. No Wheel spell augments. Area spells hit the whole pull.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round: the 90th-percentile pull with every monster's strongest attacks landing in the same 2 seconds, as a share of your health (half boxes against a wall, as the tested hunt: melee in full from at most 5 monsters). **Safe** is up to 40% (the public guides' limit), **Hard** up to 80%, **Deadly** above. It's a cautious number: real rounds rarely line every attack up.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical sorcerer has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit.

- From level 0: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level 214 to about 218, magic level 83, 9.6 minutes, December 2026: 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1,643 an hour, **1.83M raw XP an hour** (the kills times TibiaWiki's experience, within 54 points), 82k supplies and 260k healing an hour; the loot was worth 98k at NPC prices (about 610k an hour; the Hunt Analyser said 819k with its own prices). That's 1.6 times the Global drop rates' value: rare crown items swing a 10-minute sample, so the guide keeps King Aslan's 2×. The model before calibration, at 216 (mid-hunt) with magic level 83: 541 kills, 590k raw XP an hour, 116 gold of supplies a kill (the hunt: 50), damage taken 573k an hour after the pace factor (the hunt's healing: 260k). Played in half boxes against a wall, no imbuements, no Magic Shield.
- **Hero Fortress again**, the same sorcerer right after, level ~218 to ~225, 11.8 minutes: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,762 an hour, **1.96M raw XP an hour** (exactly the kills times TibiaWiki's experience), 81k supplies and 298k healing an hour; the loot was worth 161k at NPC prices (about 820k an hour), 2.0 times the Global drop rates' value. The model before calibration, at 221: 543 kills, 115 gold of supplies a kill (the hunt: 46). The two hunts set the 3.15 pace factor and the supplies cut.
- For comparison, a level 235 knight in the same instance made 1,526 kills and 1.70M raw XP an hour, with 234k supplies (the knight guide).

## Levels 50–100

No instance is safe for the typical sorcerer at 50; the least dangerous: Cyclop Edron (72% of your health in the worst round).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Hard (72%) | 230k | 70k | 17k | 53k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Deadly (2113%) | 1.42M | 880k | 450k | 430k | 4.0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Deadly (288%) | 885k | 467k | 159k | 308k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Deadly (99%) | 607k | 0 | 59k | -59k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Deadly (197%) | 548k | 281k | 56k | 225k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Deadly (330%) | 540k | 388k | 42k | 346k | 3.3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Deadly (524%) | 435k | 230k | 215k | 15k | 1.1 | Gazer Spectre 100% |

## Levels 100–150

No instance is safe for the typical sorcerer at 100; the least dangerous: Cyclop Edron (41% of your health in the worst round).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Hard (58%) | 287k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Hard (41%) | 263k | 80k | 0 | 80k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Deadly (1243%) | 2.14M | 1.33M | 235k | 1.09M | 4.0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Deadly (167%) | 1.27M | 669k | 94k | 575k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Deadly (308%) | 1.02M | 538k | 134k | 405k | 1.1 | Gazer Spectre 100% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Deadly (191%) | 672k | 483k | 15k | 468k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Deadly (121%) | 664k | 340k | 27k | 313k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Best safe XP: Cyclop Edron (303k). Best safe profit: Cyclop Edron (92k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (29%) | 303k | 92k | 0 | 92k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Hard (41%) | 440k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (652%) | 2.39M | 1.29M | 275k | 1.02M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (540%) | 1.90M | 1.42M | 194k | 1.23M | 2.9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (1010%) | 1.70M | 512k | 461k | 51k | 2.7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Deadly (189%) | 695k | 300k | 48k | 252k | 2.7 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 200–250

Best safe XP: Ravenous Lava Lurker (572k). Best safe profit: Cyclop Edron (127k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (31%) | 572k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (40%) | 440k | 134k | 7k | 127k | 2.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (75%) | 905k | 463k | 24k | 440k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (491%) | 2.73M | 1.47M | 248k | 1.23M | 2.9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Deadly (418%) | 2.18M | 1.63M | 178k | 1.45M | 2.9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (782%) | 1.99M | 599k | 358k | 241k | 2.7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Deadly (155%) | 1.03M | 443k | 68k | 375k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 250–300

Best safe XP: Ravenous Lava Lurker (621k). Best safe profit: Cyclop Edron (142k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (26%) | 621k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (39%) | 476k | 145k | 7k | 138k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (74%) | 2.03M | 1.07M | 69k | 1.00M | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (61%) | 936k | 479k | 19k | 460k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (908%) | 5.47M | 2.19M | 735k | 1.45M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (443%) | 3.67M | 1.82M | 301k | 1.52M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (334%) | 3.00M | 1.49M | 213k | 1.28M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (402%) | 2.43M | 1.23M | 551k | 677k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (629%) | 2.09M | 1.27M | 136k | 1.13M | 2.8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (177%) | 1.94M | 822k | 109k | 713k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Deadly (81%) | 1.91M | 1.49M | 82k | 1.41M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (282%) | 1.87M | 1.22M | 181k | 1.04M | 2.0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (241%) | 1.86M | 626k | 127k | 499k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (452%) | 1.60M | 1.02M | 125k | 896k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (516%) | 1.50M | 672k | 170k | 502k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (242%) | 1.41M | 679k | 126k | 552k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (415%) | 1.24M | 570k | 125k | 444k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (346%) | 480k | 287k | 261k | 26k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 300–350

Best safe XP: Ravenous Lava Lurker (679k). Best safe profit: Cyclop Edron (143k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (22%) | 679k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (33%) | 477k | 146k | 6k | 140k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (71%) | 2.35M | 1.24M | 59k | 1.18M | 4.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (69%) | 1.93M | 1.51M | 80k | 1.42M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (68%) | 961k | 690k | 8k | 682k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Hard (52%) | 940k | 481k | 18k | 464k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (767%) | 5.72M | 2.29M | 704k | 1.58M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (374%) | 3.82M | 1.89M | 291k | 1.60M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (282%) | 3.07M | 1.53M | 204k | 1.32M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (339%) | 2.51M | 1.27M | 505k | 764k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (248%) | 2.39M | 1.55M | 193k | 1.36M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (532%) | 2.20M | 1.34M | 132k | 1.20M | 2.8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (149%) | 2.05M | 865k | 106k | 759k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (203%) | 1.96M | 659k | 124k | 535k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (382%) | 1.66M | 1.06M | 124k | 934k | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (435%) | 1.58M | 707k | 165k | 542k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (204%) | 1.46M | 700k | 120k | 579k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (350%) | 1.29M | 595k | 121k | 474k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (293%) | 514k | 307k | 254k | 53k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 350–400

Best safe XP: Ancient Scarab (975k). Best safe profit: Ancient Scarab (470k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (39%) | 975k | 500k | 29k | 470k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (19%) | 708k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Safe (28%) | 541k | 165k | 9k | 156k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (63%) | 2.58M | 1.36M | 85k | 1.28M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (59%) | 2.04M | 1.59M | 84k | 1.51M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (59%) | 1.05M | 755k | 12k | 742k | 3.3 | Stonerefiner 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (663%) | 5.95M | 2.38M | 673k | 1.70M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (324%) | 4.04M | 2.00M | 288k | 1.71M | 4.3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (244%) | 3.27M | 1.63M | 204k | 1.42M | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (294%) | 2.67M | 1.35M | 491k | 857k | 2.7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (215%) | 2.57M | 1.67M | 193k | 1.48M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (460%) | 2.31M | 1.41M | 130k | 1.28M | 2.8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (129%) | 2.14M | 903k | 106k | 797k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (176%) | 2.05M | 692k | 122k | 570k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (330%) | 1.81M | 1.15M | 127k | 1.03M | 1.7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (377%) | 1.65M | 740k | 161k | 580k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (177%) | 1.54M | 739k | 118k | 621k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (303%) | 1.35M | 623k | 118k | 505k | 2.0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (253%) | 545k | 326k | 247k | 79k | 1.8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 37% of death and ice damage: fire or energy spells fit better |

## Levels 400–450

Best safe XP: Ancient Scarab (1.03M). Best safe profit: Ancient Scarab (508k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Safe (40%) | 1.03M | 530k | 22k | 508k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Safe (17%) | 757k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (56%) | 2.62M | 1.38M | 82k | 1.30M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (52%) | 2.11M | 1.64M | 83k | 1.56M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (52%) | 1.05M | 755k | 12k | 742k | 3.3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (294%) | 4.37M | 2.08M | 235k | 1.85M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (333%) | 3.99M | 2.00M | 207k | 1.80M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (366%) | 3.14M | 1.86M | 271k | 1.59M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (453%) | 2.67M | 1.52M | 628k | 895k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (334%) | 2.45M | 1.48M | 252k | 1.23M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (304%) | 2.06M | 1.19M | 159k | 1.03M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (469%) | 2.00M | 1.23M | 181k | 1.05M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (183%) | 1.70M | 1.16M | 156k | 1.00M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (203%) | 1.61M | 896k | 129k | 767k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (203%) | 1.36M | 888k | 134k | 754k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (133%) | 1.31M | 789k | 87k | 702k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (255%) | 351k | 211k | 98k | 114k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

Best safe XP: Ancient Scarab (1.04M). Best safe profit: Ancient Scarab (514k).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Hard (50%) | 2.70M | 1.42M | 80k | 1.35M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (47%) | 2.11M | 1.64M | 81k | 1.56M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (79%) | 1.77M | 935k | 74k | 861k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (73%) | 1.19M | 512k | 57k | 455k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 478k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (46%) | 1.12M | 808k | 13k | 795k | 3.3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (263%) | 4.53M | 2.16M | 229k | 1.93M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (297%) | 4.14M | 2.08M | 202k | 1.88M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (327%) | 3.25M | 1.93M | 262k | 1.66M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (405%) | 2.79M | 1.59M | 596k | 995k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (299%) | 2.56M | 1.55M | 246k | 1.30M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (272%) | 2.13M | 1.23M | 154k | 1.07M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (419%) | 2.08M | 1.28M | 176k | 1.11M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (164%) | 1.76M | 1.20M | 153k | 1.05M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (181%) | 1.67M | 930k | 125k | 805k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (182%) | 1.41M | 923k | 130k | 794k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (118%) | 1.37M | 828k | 85k | 743k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (228%) | 351k | 212k | 94k | 118k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

Best safe XP: Hero Fortress (2.39M). Best safe profit: Hero Fortress (1.20M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (38%) | 2.39M | 1.26M | 62k | 1.20M | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (37%) | 1.57M | 1.22M | 31k | 1.19M | 1.4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (72%) | 1.91M | 1.01M | 75k | 933k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (66%) | 1.21M | 523k | 55k | 469k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 500k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Hard (42%) | 1.12M | 808k | 12k | 795k | 3.3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (238%) | 4.70M | 2.24M | 224k | 2.01M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (269%) | 4.26M | 2.14M | 196k | 1.94M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (296%) | 3.35M | 1.98M | 254k | 1.73M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (366%) | 2.90M | 1.65M | 561k | 1.09M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (270%) | 2.64M | 1.60M | 239k | 1.36M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (245%) | 2.20M | 1.27M | 149k | 1.12M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (379%) | 2.16M | 1.33M | 171k | 1.16M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (148%) | 1.83M | 1.25M | 149k | 1.10M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (164%) | 1.73M | 967k | 122k | 845k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (164%) | 1.46M | 959k | 127k | 833k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (107%) | 1.43M | 861k | 82k | 778k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (206%) | 352k | 212k | 91k | 121k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

Best safe XP: Hero Fortress (2.67M). Best safe profit: Iksupan (1.76M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (40%) | 2.67M | 1.41M | 53k | 1.35M | 4.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (38%) | 2.35M | 1.83M | 71k | 1.76M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Safe (38%) | 1.12M | 808k | 12k | 795k | 3.3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (65%) | 1.91M | 1.01M | 70k | 938k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (60%) | 1.24M | 536k | 53k | 482k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 547k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (217%) | 4.84M | 2.31M | 218k | 2.09M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (245%) | 4.44M | 2.23M | 192k | 2.03M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (270%) | 3.43M | 2.04M | 246k | 1.79M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (334%) | 3.01M | 1.72M | 526k | 1.19M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (246%) | 2.74M | 1.66M | 235k | 1.42M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (224%) | 2.30M | 1.32M | 146k | 1.18M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (346%) | 2.23M | 1.37M | 166k | 1.21M | 2.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (135%) | 1.87M | 1.28M | 144k | 1.13M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (149%) | 1.78M | 996k | 118k | 878k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (150%) | 1.51M | 990k | 122k | 867k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (98%) | 1.50M | 904k | 81k | 823k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (188%) | 352k | 212k | 87k | 125k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

Best safe XP: Hero Fortress (2.84M). Best safe profit: Iksupan (1.77M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (38%) | 2.84M | 1.50M | 69k | 1.43M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (35%) | 2.36M | 1.84M | 69k | 1.77M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (77%) | 2.56M | 1.08M | 96k | 984k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (60%) | 1.91M | 1.01M | 65k | 946k | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (55%) | 1.25M | 541k | 51k | 490k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 548k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (199%) | 4.93M | 2.35M | 213k | 2.13M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (226%) | 4.51M | 2.26M | 188k | 2.08M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (248%) | 3.52M | 2.09M | 241k | 1.85M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (328%) | 3.16M | 1.94M | 240k | 1.70M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (307%) | 3.11M | 1.78M | 502k | 1.28M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (227%) | 2.81M | 1.70M | 230k | 1.47M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (206%) | 2.35M | 1.36M | 142k | 1.21M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (124%) | 1.92M | 1.31M | 141k | 1.17M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (137%) | 1.83M | 1.02M | 116k | 908k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (138%) | 1.55M | 1.02M | 120k | 899k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (90%) | 1.55M | 933k | 79k | 854k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (173%) | 353k | 212k | 85k | 127k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

Best safe XP: Hero Fortress (2.87M). Best safe profit: Iksupan (1.77M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (35%) | 2.87M | 1.51M | 68k | 1.45M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (33%) | 2.36M | 1.84M | 68k | 1.77M | 2.1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (71%) | 2.58M | 1.09M | 93k | 998k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (56%) | 2.08M | 1.10M | 67k | 1.03M | 1.1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (51%) | 1.27M | 548k | 48k | 500k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 549k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (185%) | 5.10M | 2.43M | 211k | 2.22M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (209%) | 4.59M | 2.31M | 184k | 2.12M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (230%) | 3.61M | 2.14M | 236k | 1.90M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (304%) | 3.24M | 1.99M | 236k | 1.75M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (284%) | 3.19M | 1.82M | 472k | 1.35M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (210%) | 2.89M | 1.74M | 226k | 1.52M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (191%) | 2.41M | 1.39M | 139k | 1.25M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (115%) | 1.99M | 1.35M | 141k | 1.21M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (127%) | 1.91M | 1.06M | 115k | 949k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (127%) | 1.60M | 1.05M | 117k | 928k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (83%) | 1.59M | 959k | 77k | 883k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (160%) | 353k | 213k | 83k | 130k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

Best safe XP: Hero Fortress (2.94M). Best safe profit: Iksupan (1.98M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (33%) | 2.94M | 1.55M | 68k | 1.48M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (38%) | 2.62M | 2.04M | 64k | 1.98M | 2.6 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (66%) | 2.60M | 1.10M | 90k | 1.01M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (52%) | 2.08M | 1.10M | 63k | 1.03M | 1.1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (77%) | 1.66M | 1.00M | 75k | 925k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (47%) | 1.29M | 555k | 47k | 508k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 554k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (172%) | 5.20M | 2.48M | 206k | 2.27M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (194%) | 4.77M | 2.39M | 180k | 2.21M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (214%) | 3.68M | 2.18M | 229k | 1.95M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (265%) | 3.32M | 1.90M | 444k | 1.45M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (283%) | 3.31M | 2.04M | 229k | 1.81M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (195%) | 2.99M | 1.81M | 222k | 1.58M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (177%) | 2.50M | 1.44M | 136k | 1.30M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (107%) | 2.03M | 1.39M | 137k | 1.25M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (118%) | 1.92M | 1.07M | 109k | 964k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (119%) | 1.65M | 1.08M | 114k | 966k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (149%) | 353k | 213k | 80k | 132k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

Best safe XP: Hero Fortress (2.96M). Best safe profit: Iksupan (2.06M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (31%) | 2.96M | 1.56M | 66k | 1.49M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | 2.72M | 2.12M | 61k | 2.06M | 2.8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (62%) | 2.67M | 1.13M | 89k | 1.04M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (48%) | 2.08M | 1.10M | 59k | 1.04M | 1.1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (72%) | 1.70M | 1.03M | 74k | 954k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Hard (52%) | 1.52M | 741k | 55k | 686k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (161%) | 5.36M | 2.55M | 202k | 2.35M | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (182%) | 4.82M | 2.42M | 176k | 2.24M | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (200%) | 3.78M | 2.24M | 225k | 2.01M | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (247%) | 3.39M | 1.94M | 412k | 1.53M | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (264%) | 3.38M | 2.08M | 224k | 1.86M | 2.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (183%) | 3.06M | 1.85M | 218k | 1.63M | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (166%) | 2.57M | 1.48M | 134k | 1.35M | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (100%) | 2.09M | 1.43M | 134k | 1.29M | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (111%) | 2.00M | 1.12M | 109k | 1.01M | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (111%) | 1.70M | 1.11M | 113k | 1.00M | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (139%) | 354k | 213k | 79k | 135k | 1.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

Best safe XP: Hero Fortress (2.97M). Best safe profit: Iksupan (2.09M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (29%) | 2.97M | 1.57M | 65k | 1.50M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (36%) | 2.76M | 2.15M | 58k | 2.09M | 2.8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (58%) | 2.78M | 1.18M | 87k | 1.09M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (80%) | 2.69M | 908k | 98k | 810k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (46%) | 2.28M | 1.20M | 62k | 1.14M | 1.1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (531%) | 7.63M | 4.84M | 1.74M | 3.10M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (739%) | 6.08M | 4.84M | 2.35M | 2.49M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (469%) | 5.50M | 3.36M | 970k | 2.39M | 4.2 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (540%) | 4.31M | 2.37M | 2.20M | 166k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 301k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (802%) | 4.18M | 2.82M | 1.43M | 1.40M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (510%) | 3.63M | 2.12M | 760k | 1.36M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (552%) | 3.20M | 1.62M | 1.64M | -20k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 159k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (495%) | 2.05M | 1.30M | 798k | 498k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (259%) | 1.97M | 317k | 189k | 128k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (662%) | 1.58M | 840k | 1.13M | -290k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

Best safe XP: Hero Fortress (2.98M). Best safe profit: Iksupan (2.13M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (27%) | 2.98M | 1.57M | 64k | 1.51M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (40%) | 2.82M | 2.19M | 85k | 2.11M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 2.13M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (55%) | 2.80M | 1.18M | 85k | 1.10M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (75%) | 2.70M | 910k | 94k | 816k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (43%) | 2.28M | 1.20M | 59k | 1.14M | 1.1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (501%) | 7.77M | 4.93M | 1.71M | 3.23M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (697%) | 6.24M | 4.96M | 2.32M | 2.64M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (443%) | 6.00M | 3.67M | 1.03M | 2.64M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (509%) | 4.42M | 2.43M | 2.18M | 253k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 355k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (756%) | 4.28M | 2.89M | 1.40M | 1.49M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (481%) | 3.72M | 2.17M | 738k | 1.43M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (521%) | 3.27M | 1.66M | 1.61M | 49k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 197k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (466%) | 2.11M | 1.33M | 781k | 551k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (244%) | 2.01M | 325k | 186k | 139k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (624%) | 1.62M | 861k | 1.11M | -249k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

Best safe XP: Hero Fortress (3.22M). Best safe profit: Iksupan (2.31M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (26%) | 3.22M | 1.70M | 70k | 1.63M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (38%) | 3.05M | 2.37M | 63k | 2.31M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (52%) | 2.95M | 1.25M | 88k | 1.16M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (71%) | 2.86M | 964k | 97k | 867k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Hard (41%) | 2.32M | 1.23M | 59k | 1.17M | 1.1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (474%) | 8.07M | 5.13M | 1.73M | 3.40M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (659%) | 6.44M | 5.12M | 2.32M | 2.80M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (419%) | 6.20M | 3.79M | 1.02M | 2.77M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (481%) | 4.53M | 2.49M | 2.16M | 336k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 410k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (715%) | 4.40M | 2.97M | 1.39M | 1.58M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (454%) | 3.84M | 2.24M | 732k | 1.51M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (492%) | 3.37M | 1.71M | 1.60M | 110k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 234k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (441%) | 2.16M | 1.36M | 757k | 604k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (231%) | 2.07M | 335k | 184k | 151k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (590%) | 1.66M | 883k | 1.09M | -208k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

Best safe XP: Hero Fortress (3.23M). Best safe profit: Iksupan (2.31M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (24%) | 3.23M | 1.70M | 69k | 1.63M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (36%) | 3.05M | 2.37M | 62k | 2.31M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Safe (38%) | 2.32M | 1.23M | 56k | 1.17M | 1.1 | Gazer Spectre 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (49%) | 2.97M | 1.25M | 86k | 1.17M | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (67%) | 2.86M | 964k | 95k | 869k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (449%) | 8.25M | 5.24M | 1.70M | 3.53M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (625%) | 6.57M | 5.23M | 2.29M | 2.94M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (398%) | 6.34M | 3.88M | 997k | 2.88M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (457%) | 4.67M | 2.57M | 2.15M | 419k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 463k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (678%) | 4.51M | 3.05M | 1.37M | 1.68M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (431%) | 3.93M | 2.29M | 711k | 1.58M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (467%) | 3.45M | 1.75M | 1.57M | 176k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 273k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (418%) | 2.22M | 1.40M | 741k | 659k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (219%) | 2.13M | 343k | 181k | 162k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (560%) | 1.70M | 906k | 1.07M | -169k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

Best safe XP: Hero Fortress (3.24M). Best safe profit: Iksupan (2.34M).

| Instance | From level | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Safe (23%) | 3.24M | 1.71M | 68k | 1.64M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | 3.09M | 2.41M | 93k | 2.31M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 2.34M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (57%) | 4.10M | 1.73M | 130k | 1.60M | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (78%) | 3.77M | 2.45M | 152k | 2.30M | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (64%) | 2.95M | 995k | 92k | 903k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (427%) | 8.42M | 5.35M | 1.68M | 3.67M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (594%) | 6.72M | 5.34M | 2.25M | 3.09M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (378%) | 6.49M | 3.97M | 973k | 2.99M | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (434%) | 4.77M | 2.62M | 2.12M | 507k | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (645%) | 4.61M | 3.12M | 1.35M | 1.77M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (410%) | 4.03M | 2.35M | 695k | 1.66M | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (444%) | 3.52M | 1.79M | 1.54M | 245k | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 310k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (398%) | 2.27M | 1.43M | 721k | 713k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (208%) | 2.16M | 349k | 176k | 172k | 1.2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (533%) | 1.74M | 926k | 1.05M | -126k | 2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells and the 15.25 vocation changes (Death Echo, stances, wands, Mana Buffer).
- Canary (open-source server): spawns, monster attacks and resistances, spell damage formulas.
- tibiamaps.io for the links.
