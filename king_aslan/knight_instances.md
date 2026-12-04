# King Aslan instanced hunts: knight (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo knight makes in each one, 50 levels at a time, with the same model as the [public knight guides](../README.md). Nothing here is tested yet: log your hunts and the numbers can be corrected.

## The short version
- Best raw XP per hour among the instances the typical knight handles safely: 50: 72k (Cyclop Edron); 100: 260k (Ravenous Lava Lurker); 150: none safe; 200: none safe; 250: 686k (Iksupan); 300: 712k (Iksupan); 400: none safe; 500: 1.14M (Energy Library); 600: 1.20M (Energy Library); 800: none safe; 1000: none safe.
- **Danger:** many instances hit harder than the typical knight of their bracket can take. They stay in the tables, marked **Hard** or **Deadly**: a stronger set, protection imbuements, more levels or a team make them work.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: `exori gran` > `exori scu` > `exori min`. Below level 90 (no `exori gran` yet) `exori` takes its turns.
  - One monster: `exori ico scu` > `exori gran ico`.
  - Healing: `exura ico` at 90% health, `exura gran ico` at 70%, great health potion at 50%, great mana potion at 60% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## How the numbers are made
- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is the public guides' typical knight: their gear and skill path below level 500, a bought level 500+ knight with an elemental sword matched to the monsters from 500. Kit: Basic Vampirism and two Basic Voids (helmet and weapon). Wheel of Destiny: Front Sweep augment I from 100, Combat Mastery from 300.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn coming back as on Global. The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is the worst round: the 90th-percentile pull with every monster's strongest attacks landing in the same 2 seconds, as a share of your health. **Safe** is up to 40% (the public guides' limit), **Hard** up to 80%, **Deadly** above. It's a cautious number: real rounds rarely line every attack up.
- Each band shows the instances of its level bracket, at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical knight has none of the late-game defences (Wheel of Destiny defence perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## The brackets
- Levels 0–150: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- Levels 150–250: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- Levels 250–400: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- Levels 400–800: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- Levels 800+: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Levels 50–100 (instances for 0–150)

Best safe XP: Cyclop Edron (72k). Best safe profit: Cyclop Edron (-2k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | Safe (27%) | 72k | 11k | 13k | -2k | 1.6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | Hard (45%) | 165k | 0 | 55k | -55k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | Deadly (1064%) | 359k | 111k | 462k | -351k | 4.0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | Deadly (124%) | 201k | 53k | 129k | -76k | 3.1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | Deadly (165%) | 167k | 60k | 33k | 27k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | Deadly (101%) | 162k | 42k | 61k | -20k | 2.6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

No numbers here: Gazer Spectre.

## Levels 100–150 (instances for 0–150)

Best safe XP: Ravenous Lava Lurker (260k). Best safe profit: Cyclop Edron (-2k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | Safe (21%) | 260k | 0 | 30k | -30k | 1 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | Safe (29%) | 117k | 18k | 31k | -13k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | Hard (66%) | 481k | 127k | 141k | -15k | 3.5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | Hard (57%) | 232k | 59k | 65k | -5k | 3.3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | Hard (78%) | 228k | 82k | 42k | 40k | 3.3 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | Deadly (532%) | 868k | 269k | 485k | -217k | 4.3 | Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -183k/h |

No numbers here: Gazer Spectre.

## Levels 150–200 (instances for 150–250)

No instance is safe for the typical knight at 150; the least dangerous: West Oramond (79% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | Hard (79%) | 383k | 83k | 92k | -9k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 17k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | Deadly (198%) | 711k | 266k | 296k | -30k | 3.1 | Werelion 51%, Werelioness 49%; most profit one group at a time: 1k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | Deadly (221%) | 407k | 110k | 455k | -346k | 2.9 | Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -192k/h |

No numbers here: Burster Spectre.

## Levels 200–250 (instances for 150–250)

No instance is safe for the typical knight at 200; the least dangerous: West Oramond (59% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | Hard (59%) | 432k | 93k | 86k | 8k | 3.3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; most profit one group at a time: 30k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | Deadly (148%) | 795k | 298k | 273k | 24k | 3.1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | Deadly (166%) | 472k | 127k | 442k | -315k | 2.9 | Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -171k/h |

No numbers here: Burster Spectre.

## Levels 250–300 (instances for 250–400)

Best safe XP: Iksupan (686k). Best safe profit: Iksupan (139k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | Safe (40%) | 686k | 267k | 128k | 139k | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | Hard (59%) | 720k | 152k | 136k | 16k | 1.9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | Deadly (320%) | 1.83M | 365k | 1.12M | -755k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -555k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | Deadly (157%) | 1.36M | 337k | 563k | -226k | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; most profit one group at a time: -162k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | Deadly (113%) | 942k | 234k | 373k | -139k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7%; most profit one group at a time: -65k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | Deadly (95%) | 797k | 259k | 322k | -63k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7%; most profit one group at a time: 14k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | Deadly (256%) | 707k | 215k | 301k | -86k | 2.8 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Deadly (156%) | 704k | 225k | 168k | 57k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | Deadly (143%) | 663k | 168k | 897k | -729k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -348k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Deadly (128%) | 603k | 181k | 267k | -85k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | Deadly (86%) | 555k | 94k | 254k | -160k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | Deadly (89%) | 411k | 99k | 255k | -156k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | Deadly (176%) | 409k | 92k | 314k | -223k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | Deadly (137%) | 111k | 28k | 566k | -538k | 2.0 | Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; takes 43% of physical damage: an elemental weapon helps |

## Levels 300–350 (instances for 250–400)

Best safe XP: Iksupan (712k). Best safe profit: Iksupan (161k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | Safe (33%) | 712k | 277k | 116k | 161k | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | Hard (59%) | 1.12M | 237k | 202k | 35k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | Hard (79%) | 870k | 283k | 297k | -14k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7%; most profit one group at a time: 40k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | Hard (72%) | 617k | 104k | 237k | -133k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | Hard (74%) | 461k | 111k | 238k | -127k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | Deadly (266%) | 1.96M | 391k | 1.07M | -680k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -507k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | Deadly (131%) | 1.49M | 369k | 537k | -168k | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; most profit one group at a time: -115k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | Deadly (223%) | 1.42M | 433k | 511k | -78k | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit one group at a time: -50k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | Deadly (94%) | 1.04M | 258k | 349k | -92k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7%; most profit one group at a time: -31k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Deadly (130%) | 760k | 243k | 148k | 95k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | Deadly (119%) | 727k | 184k | 870k | -686k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -327k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Deadly (106%) | 669k | 201k | 251k | -49k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | Deadly (147%) | 452k | 101k | 299k | -197k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | Deadly (107%) | 12k | 3k | 125k | -122k | 2.0 | Gazer Spectre 47%, Ripper Spectre 26%, Arachnophobica 20%; takes 36% of physical damage: an elemental weapon helps |

## Levels 350–400 (instances for 250–400)

Best safe XP: Iksupan (789k). Best safe profit: Iksupan (190k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | Safe (28%) | 789k | 307k | 117k | 190k | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | Hard (51%) | 1.20M | 253k | 197k | 56k | 2.4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | Hard (68%) | 951k | 309k | 292k | 17k | 2.7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7%; most profit one group at a time: 59k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | Hard (61%) | 657k | 111k | 226k | -115k | 1.4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | Hard (64%) | 502k | 120k | 230k | -110k | 1.2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | Deadly (228%) | 2.11M | 422k | 1.07M | -646k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -477k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | Deadly (112%) | 1.61M | 399k | 535k | -136k | 4.4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; most profit one group at a time: -88k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | Deadly (191%) | 1.53M | 467k | 507k | -40k | 3.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | Deadly (81%) | 1.10M | 273k | 339k | -66k | 2.3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7%; most profit one group at a time: -12k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Deadly (112%) | 841k | 269k | 150k | 119k | 1.7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | Deadly (102%) | 789k | 199k | 876k | -677k | 2.7 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -316k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Deadly (91%) | 718k | 216k | 242k | -26k | 1.8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | Deadly (126%) | 486k | 109k | 292k | -183k | 1.7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | Deadly (118%) | 54k | 13k | 636k | -622k | 2.8 | Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 19%; takes 33% of physical damage: an elemental weapon helps; most profit one group at a time: -548k/h |

## Levels 400–450 (instances for 400–800)

No instance is safe for the typical knight at 400; the least dangerous: Energy Library (43% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Hard (69%) | 847k | 289k | 472k | -183k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: -66k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Hard (43%) | 571k | 172k | 142k | 31k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Hard (64%) | 557k | 155k | 252k | -97k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Hard (65%) | 437k | 143k | 289k | -146k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Deadly (124%) | 1.58M | 469k | 603k | -135k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Deadly (98%) | 1.32M | 315k | 497k | -182k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit one group at a time: -81k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Deadly (112%) | 1.25M | 315k | 421k | -106k | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Deadly (107%) | 1.08M | 327k | 447k | -120k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14%; most profit one group at a time: -85k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (169%) | 1.03M | 317k | 614k | -297k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: -160k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (145%) | 883k | 252k | 863k | -611k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Deadly (95%) | 865k | 261k | 465k | -205k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: -91k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Deadly (102%) | 670k | 193k | 315k | -122k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500 (instances for 400–800)

Best safe XP: Energy Library (596k). Best safe profit: Energy Library (50k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (38%) | 596k | 180k | 130k | 50k | 1.2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Hard (61%) | 866k | 295k | 452k | -156k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: -48k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Hard (57%) | 588k | 164k | 246k | -82k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Hard (58%) | 461k | 151k | 283k | -132k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Deadly (110%) | 1.64M | 486k | 587k | -101k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Deadly (87%) | 1.37M | 326k | 482k | -156k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit one group at a time: -63k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Deadly (99%) | 1.29M | 324k | 404k | -80k | 3.5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Deadly (95%) | 1.13M | 340k | 433k | -93k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14%; most profit one group at a time: -62k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (150%) | 1.07M | 329k | 599k | -270k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: -140k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (129%) | 927k | 265k | 850k | -586k | 2.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Deadly (84%) | 903k | 272k | 454k | -182k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: -74k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Deadly (91%) | 699k | 201k | 305k | -104k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550 (instances for 400–800)

Best safe XP: Energy Library (1.14M). Best safe profit: Energy Library (139k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (40%) | 1.14M | 346k | 236k | 110k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22%; most profit one group at a time: 139k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Hard (70%) | 1.57M | 374k | 376k | -2k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit one group at a time: 38k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Hard (77%) | 1.29M | 390k | 340k | 50k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Hard (71%) | 1.08M | 325k | 380k | -54k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 25k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Hard (48%) | 1.05M | 357k | 349k | 8k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: 66k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Hard (74%) | 863k | 248k | 234k | 15k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Hard (45%) | 702k | 196k | 182k | 14k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Hard (48%) | 570k | 187k | 217k | -31k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Deadly (93%) | 1.84M | 547k | 489k | 57k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Deadly (88%) | 1.64M | 411k | 348k | 64k | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (125%) | 1.27M | 391k | 491k | -99k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: -21k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (104%) | 1.13M | 324k | 681k | -356k | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600 (instances for 400–800)

Best safe XP: Energy Library (1.18M). Best safe profit: Energy Library (150k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (37%) | 1.18M | 357k | 225k | 132k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Safe (39%) | 702k | 239k | 156k | 84k | 1.6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Hard (80%) | 1.69M | 424k | 336k | 88k | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Hard (64%) | 1.61M | 384k | 363k | 21k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit one group at a time: 55k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Hard (70%) | 1.32M | 399k | 326k | 73k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Hard (64%) | 1.11M | 335k | 368k | -33k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 42k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Hard (67%) | 889k | 256k | 224k | 32k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Hard (41%) | 710k | 198k | 167k | 31k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Hard (44%) | 580k | 190k | 204k | -14k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Deadly (85%) | 1.91M | 565k | 478k | 87k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (114%) | 1.30M | 400k | 474k | -74k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: -2k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (94%) | 1.17M | 335k | 668k | -333k | 2.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650 (instances for 400–800)

Best safe XP: Energy Library (1.20M). Best safe profit: Energy Library (159k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (34%) | 1.20M | 364k | 211k | 152k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Safe (40%) | 1.10M | 376k | 323k | 53k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: 100k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Safe (38%) | 734k | 205k | 158k | 47k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Safe (40%) | 598k | 196k | 195k | 843 | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Hard (78%) | 1.94M | 575k | 461k | 114k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Hard (73%) | 1.73M | 435k | 323k | 112k | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Hard (59%) | 1.65M | 392k | 349k | 44k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit one group at a time: 71k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Hard (64%) | 1.36M | 411k | 315k | 96k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Hard (59%) | 1.15M | 345k | 357k | -11k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 59k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Hard (62%) | 914k | 263k | 213k | 50k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (96%) | 1.39M | 396k | 771k | -375k | 3.3 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: -309k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (104%) | 1.34M | 412k | 464k | -51k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: 16k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700 (instances for 400–800)

Best safe XP: Energy Library (1.24M). Best safe profit: Energy Library (175k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (31%) | 1.24M | 375k | 200k | 175k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Safe (37%) | 1.13M | 387k | 309k | 78k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: 119k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Safe (35%) | 759k | 212k | 148k | 64k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Safe (37%) | 612k | 201k | 182k | 18k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Hard (72%) | 1.97M | 584k | 442k | 142k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Hard (67%) | 1.77M | 443k | 307k | 136k | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Hard (54%) | 1.69M | 403k | 335k | 67k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit one group at a time: 89k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Hard (59%) | 1.39M | 420k | 300k | 120k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Hard (54%) | 1.18M | 356k | 344k | 12k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 77k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Hard (57%) | 942k | 271k | 203k | 68k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (90%) | 1.48M | 422k | 795k | -374k | 3.5 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: -285k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (96%) | 1.36M | 420k | 445k | -25k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: 36k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750 (instances for 400–800)

Best safe XP: Energy Library (1.27M). Best safe profit: Energy Library (196k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (29%) | 1.27M | 384k | 188k | 196k | 1.9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Safe (34%) | 1.16M | 396k | 296k | 100k | 2.3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: 130k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Safe (32%) | 774k | 216k | 136k | 80k | 1.4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Safe (34%) | 632k | 207k | 174k | 33k | 1.5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Hard (67%) | 2.02M | 600k | 430k | 170k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Hard (63%) | 1.80M | 452k | 294k | 158k | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Hard (50%) | 1.73M | 413k | 323k | 90k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Hard (55%) | 1.43M | 432k | 288k | 143k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Hard (50%) | 1.21M | 365k | 332k | 33k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 94k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Hard (53%) | 971k | 280k | 194k | 85k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Deadly (84%) | 1.51M | 431k | 777k | -346k | 3.5 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: -260k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (89%) | 1.40M | 431k | 434k | -3k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: 53k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800 (instances for 400–800)

Best safe XP: Falcon Bastion (1.40M). Best safe profit: Energy Library (219k).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Safe (40%) | 1.40M | 479k | 389k | 90k | 3.1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit one group at a time: 143k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Safe (40%) | 1.37M | 383k | 358k | 25k | 2.2 | Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit one group at a time: 96k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Safe (38%) | 1.36M | 409k | 202k | 207k | 2.1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Safe (40%) | 1.14M | 373k | 438k | -64k | 2.2 | Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit one group at a time: 49k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Hard (62%) | 2.07M | 615k | 416k | 198k | 3.3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Hard (58%) | 1.85M | 464k | 281k | 183k | 3.9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Hard (47%) | 1.77M | 423k | 310k | 113k | 3.2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Hard (78%) | 1.55M | 443k | 762k | -319k | 3.5 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit with pulls of up to 2: -235k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Hard (51%) | 1.46M | 442k | 275k | 167k | 3.0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Hard (47%) | 1.24M | 372k | 317k | 55k | 1.9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; most profit one group at a time: 112k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Hard (49%) | 1.00M | 289k | 185k | 104k | 1.5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Deadly (83%) | 1.43M | 441k | 419k | 22k | 3.1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit one group at a time: 72k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850 (instances for 800+)

No instance is safe for the typical knight at 800; the least dangerous: Mirrored Nightmare (90% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Deadly (175%) | 2.50M | 794k | 2.06M | -1.26M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -670k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Deadly (155%) | 2.34M | 715k | 1.24M | -527k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit one group at a time: -315k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Deadly (254%) | 2.01M | 801k | 2.65M | -1.84M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -941k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Deadly (255%) | 1.84M | 624k | 1.65M | -1.03M | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Deadly (218%) | 1.83M | 487k | 2.28M | -1.80M | 2.7 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.04M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Deadly (165%) | 1.69M | 428k | 1.64M | -1.22M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -593k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Deadly (90%) | 1.53M | 123k | 977k | -854k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -429k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Deadly (142%) | 1.30M | 379k | 891k | -512k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Deadly (159%) | 1.19M | 329k | 2.02M | -1.69M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -944k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Deadly (152%) | 949k | 299k | 1.03M | -734k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900 (instances for 800+)

No instance is safe for the typical knight at 850; the least dangerous: Mirrored Nightmare (85% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Deadly (165%) | 2.55M | 810k | 2.04M | -1.23M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -645k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Deadly (146%) | 2.40M | 733k | 1.23M | -498k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit one group at a time: -294k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Deadly (210%) | 2.16M | 575k | 2.74M | -2.17M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.03M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Deadly (239%) | 2.06M | 820k | 2.63M | -1.81M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -919k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Deadly (240%) | 1.89M | 638k | 1.64M | -998k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Deadly (155%) | 1.73M | 438k | 1.63M | -1.19M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -572k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Deadly (85%) | 1.57M | 126k | 968k | -842k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -423k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Deadly (133%) | 1.33M | 387k | 879k | -492k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Deadly (149%) | 1.23M | 339k | 2.02M | -1.68M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -927k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Deadly (143%) | 974k | 307k | 1.02M | -717k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950 (instances for 800+)

No instance is safe for the typical knight at 900; the least dangerous: Mirrored Nightmare (80% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Hard (80%) | 1.62M | 131k | 961k | -831k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -410k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Deadly (156%) | 2.66M | 844k | 2.04M | -1.19M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -621k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Deadly (137%) | 2.49M | 760k | 1.23M | -467k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit one group at a time: -268k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Deadly (198%) | 2.22M | 593k | 2.74M | -2.15M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -1.01M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Deadly (225%) | 2.14M | 852k | 2.63M | -1.78M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -891k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Deadly (227%) | 1.96M | 662k | 1.63M | -973k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Deadly (146%) | 1.78M | 451k | 1.62M | -1.17M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -558k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Deadly (126%) | 1.38M | 401k | 877k | -476k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Deadly (141%) | 1.26M | 347k | 2.01M | -1.66M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -920k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Deadly (135%) | 1.00M | 317k | 1.02M | -703k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000 (instances for 800+)

No instance is safe for the typical knight at 950; the least dangerous: Mirrored Nightmare (76% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Hard (76%) | 1.66M | 134k | 948k | -814k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -396k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Deadly (147%) | 2.72M | 863k | 2.02M | -1.16M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -597k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Deadly (130%) | 2.55M | 779k | 1.21M | -435k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit one group at a time: -246k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Deadly (187%) | 2.28M | 607k | 2.72M | -2.11M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -992k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Deadly (214%) | 2.20M | 875k | 2.62M | -1.74M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -867k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Deadly (215%) | 2.00M | 678k | 1.62M | -941k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Deadly (139%) | 1.82M | 462k | 1.61M | -1.14M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -541k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Deadly (119%) | 1.41M | 411k | 867k | -456k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Deadly (134%) | 1.30M | 357k | 2.00M | -1.64M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -901k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Deadly (128%) | 1.03M | 325k | 1.01M | -683k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+ (instances for 800+)

No instance is safe for the typical knight at 1000; the least dangerous: Mirrored Nightmare (72% of your health in the worst round).

| Instance | Danger | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Hard (72%) | 1.70M | 137k | 934k | -797k | 1.9 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -381k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Deadly (140%) | 2.78M | 884k | 2.00M | -1.12M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -575k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Deadly (124%) | 2.61M | 798k | 1.20M | -402k | 4.5 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit one group at a time: -223k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Deadly (178%) | 2.35M | 626k | 2.72M | -2.09M | 3.2 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -974k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Deadly (203%) | 2.26M | 897k | 2.60M | -1.70M | 4.0 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -851k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Deadly (204%) | 2.05M | 694k | 1.60M | -908k | 3.5 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Deadly (132%) | 1.87M | 473k | 1.59M | -1.11M | 2.4 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -526k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Deadly (113%) | 1.45M | 422k | 856k | -435k | 3.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Deadly (127%) | 1.33M | 366k | 1.98M | -1.61M | 2.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -882k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Deadly (122%) | 1.06M | 333k | 996k | -662k | 1.7 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Gazer Spectre** (0–150): the typical knight can't kill its monsters: they take 15% of physical damage.
- **Burster Spectre** (150–250): the typical knight can't kill its monsters: they take 0% of physical damage.
- **Pumin Seal** (400–800): no spawns for it in the Canary map data.
- **Undead Seal** (400–800): no spawns for it in the Canary map data.
- **Crypt PT** (800+): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (800+): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their level brackets.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells (June 2026 values).
- Canary (open-source server): spawns, monster attacks and resistances.
- tibiamaps.io for the links.
