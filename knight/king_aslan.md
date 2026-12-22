# King Aslan instanced hunts: knight (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo knight makes in each one, 50 levels at a time, with the same model as the [public knight guides](../game_mechanics.md#how-the-numbers-are-made), calibrated on one tested hunt (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical knight handles safely: 50: 434k (Stonerefiner); 100: 1.08M (Hero Fortress); 150: 1.40M (Hero Fortress); 200: 1.55M (Hero Fortress); 250: 1.74M (Hero Fortress); 300: 2.88M (Asura Mirror); 400: 3.20M (Asura Mirror); 500: 4.51M (Winter Court); 600: 4.77M (Winter Court); 800: 5.59M (Nagas); 1000: 6.19M (Nagas).
- **Danger:** some instances hit harder than the typical knight of their bracket can take. They stay in the tables, marked **Hard** or **Deadly**: a stronger set, protection imbuements, more levels or a team make them work.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: `exori gran` > `exori scu` > `exori mas`. Below level 90 (no `exori gran` yet) `exori` takes its turns. In a tested A/B at level 300 (Hero instance), `exori mas` in the third slot killed 11% faster than `exori min`.
  - One monster: `exori ico scu` > `exori gran ico`.
  - Healing: `exura ico` at 90% health, `exura gran ico` at 70%, great health potion at 50%, great mana potion at 60% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Blood Rage (`utito tempo`) is not in the numbers.** In the tested Hero hunt it gave about **15% more kills and raw XP** and **about 25% more profit** (fights end sooner, so fewer spells and mana potions per kill), but **about 50% more healing**: you take 15% more damage. Turn it on while the healing is comfortable; switch to Protector (`utamo tempo`) when a box goes wrong.
- **Two-handed sword after Combat Mastery (about level 300, 250 Wheel points in its quarter).** Combat Mastery adds 1% damage per 14% of the target's missing health (12% and 10% at stages 2 and 3), **doubled with a two-handed weapon**: about +7% over a kill instead of +3.6% at stage 1, +10% instead of +5% at stage 3. Two-handed swords also hit harder. You give up the shield's side: Combat Mastery's damage reduction at low health (doubled with a shield), Battle Healing (tripled with a shield), and Shield Slam (`exori scu`) and Shield Bash (`exori ico scu`), which need a shield. Macro then: `exori gran` > `exori` > `exori mas` on two or more, `exori gran ico` > `exori ico` on one. Below Combat Mastery the shield is the safer pick. **The numbers keep the one-handed sword and shield** (all tested hunts used them).
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the guide splits each kill into fighting and walking + looting. On six tested hunts (levels 235 to 330: the Hero instance and Asura Mirror; Blood Rage taken out), the real fights were 1.22 times faster than the model's near level 220 and 1.49 times faster from 300 (a straight line between, flat outside: gear, Wheel and macros add damage the model doesn't track), and walking + looting took only 0.1 seconds a kill (area looting, a dense private instance; the model counts about 2.7). So instances with long fights (monsters with a lot of health) get a smaller boost than Hero's short ones. Kills, XP, loot and supplies per hour follow, as far as the respawn allows; the six hunts land within 3% of the guide. A Were Hyenas hunt at 272 went 1.5 times slower than this: every pull there has a worst round of 63% or more, so it is left out. Supplies per kill are cut to 92%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## The numbers in this guide
How the model works: [Game mechanics](../game_mechanics.md#how-the-numbers-are-made). What this guide adds:

- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is the public guides' typical knight: their gear and skill path below level 500, a bought level 500+ knight with an elemental sword matched to the monsters from 500. Kit: no imbuements in the numbers (as the tested hunts). A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP. Wheel of Destiny: Groundshaker augment (`exori mas` cooldown 8 to 6 seconds) from 100, Combat Mastery from 300.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) with 10 monsters (or as many as the spawns let you gather) on you (4 in melee, the rest from range, in the instance's usual mix): each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura ico`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health. **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- **Steady** is the damage you take an hour against your strongest heal spell cast every second (100%: it heals non-stop just to keep up; above that, potions cover the rest). **Light** is up to 75%, **Heavy** up to 150%, **Too heavy** above: even the spell and a potion every second barely keep up.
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

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Crystalline Sword (62; often cheap on the market), or Mystic Blade (60) from the Scrapper round of the [Barbarian Arena Quest](https://tibia.fandom.com/wiki/Barbarian_Arena_Quest); Magic Plate Armor, Zaoan Helmet, Zaoan Legs, Rift Shield, Guardian Boots (70), Gearwheel Chain (75), Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Relic Sword (50), Golden Armor, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impact:** Blacksteel Sword (42) to Crystalline Sword (47) is about +11% damage at level 80 (sword 76). Zaoan Helmet and Legs take 7% off physical damage, which means fewer health potions.

Best safe XP: Stonerefiner (434k). Best safe profit: Stonerefiner (210k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (32%) | Light (30%) | 434k | 312k | 107k | 205k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (20%) | Light (27%) | 319k | 97k | 114k | -16k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (43%) | Heavy (113%) | 505k | 259k | 197k | 61k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (68%) | Too heavy (172%) | 459k | 242k | 238k | 4k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (428%) | Too heavy (858%) | 827k | 512k | 745k | -233k | 5.6 | Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -154k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (106%) | Heavy (128%) | 356k | 0 | 213k | -213k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -64k/h |

No numbers here: Gazer Spectre.

## Levels 100–150

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Crystalline Sword (62; often cheap on the market), or Mystic Blade (60) from the Scrapper round of the [Barbarian Arena Quest](https://tibia.fandom.com/wiki/Barbarian_Arena_Quest); Magic Plate Armor, Zaoan Helmet, Zaoan Legs, Rift Shield, Guardian Boots (70), Gearwheel Chain (75), Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Relic Sword (50), Golden Armor, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impact:** Blacksteel Sword (42) to Crystalline Sword (47) is about +11% damage at level 80 (sword 76). Zaoan Helmet and Legs take 7% off physical damage, which means fewer health potions.

Best safe XP: Hero Fortress (1.08M). Best safe profit: Stonerefiner (390k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (29%) | Heavy (92%) | 1.08M | 571k | 260k | 311k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (19%) | Light (59%) | 896k | 459k | 241k | 218k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (13%) | Light (14%) | 744k | 535k | 158k | 377k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (7%) | Light (12%) | 542k | 165k | 176k | -10k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (48%) | Heavy (80%) | 792k | 0 | 291k | -291k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -51k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (207%) | Too heavy (555%) | 1.83M | 1.13M | 846k | 286k | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |

No numbers here: Gazer Spectre.

## Levels 150–200

**Gear**

- **Realistic:** Shiny Blade (120; cheap on new servers), Prismatic Armor (120: physical 5%, speed +15), Zaoan Helmet, Zaoan Legs, Prismatic Shield (150: physical 4%, shielding +2), Draken Boots (80: speed +15) or Guardian Boots, Foxtail Amulet (100: physical 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), The Curse Spreads mission), Butterfly Ring.
- **Cheap:** keep the Crystalline Sword, Magic Plate Armor, Rift Shield and Gearwheel Chain.
- **Impact:** Crystalline Sword to Shiny Blade (49, sword +1) is about +4% damage at level 150 (sword 89). Foxtail, Prismatic Armor and Prismatic Shield take another 14% off physical damage: much less healing needed.

Best safe XP: Hero Fortress (1.40M). Best safe profit: Hero Fortress (474k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (17%) | Heavy (76%) | 1.40M | 736k | 262k | 474k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (11%) | Light (47%) | 1.03M | 526k | 228k | 297k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (32%) | Heavy (90%) | 1.01M | 444k | 203k | 241k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (8%) | Light (11%) | 850k | 611k | 159k | 451k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (4%) | Light (9%) | 634k | 193k | 184k | 10k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (29%) | Light (72%) | 243k | 0 | 58k | -58k | 1.9 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -29k/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (93%) | Too heavy (216%) | 1.34M | 1.02M | 456k | 564k | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (146%) | Too heavy (298%) | 573k | 309k | 522k | -213k | 3.5 | Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -113k/h |

No numbers here: Burster Spectre.

## Levels 200–250

**Gear**

- **Realistic:** Cobra Sword (220: attack 52, sword +3, 2 slots), Fabulous Legs (225: sword +2, physical 4%), Gnome Shield (200: physical 6%, energy 8%, shielding +2); with Prismatic Armor, Zaoan Helmet, Draken Boots, Foxtail Amulet and Butterfly Ring.
- **Cheap:** Shiny Blade, Prismatic Armor, Prismatic Shield, Zaoan Helmet, Zaoan Legs, Draken Boots.
- **Impact:** Shiny Blade to Cobra Sword is about +7% damage at level 250 (sword 98); Fabulous Legs add about 1.8% more.

Best safe XP: Hero Fortress (1.55M). Best safe profit: Stonerefiner (611k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (12%) | Light (64%) | 1.55M | 820k | 252k | 568k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (8%) | Light (44%) | 1.23M | 629k | 226k | 404k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (23%) | Light (73%) | 1.08M | 475k | 189k | 286k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (5%) | Light (11%) | 1.06M | 761k | 161k | 600k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (3%) | Light (7%) | 687k | 210k | 169k | 40k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (21%) | Light (64%) | 274k | 0 | 52k | -52k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -24k/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (69%) | Too heavy (188%) | 1.53M | 1.16M | 438k | 721k | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (109%) | Too heavy (260%) | 668k | 360k | 513k | -153k | 3.5 | Ripper Spectre 59%, Arachnophobica 41%; most profit one group at a time: -78k/h |

No numbers here: Burster Spectre.

## Levels 250–300

**Gear**

- **Realistic:** Cobra Sword (220: attack 52, sword +3, 2 slots), Fabulous Legs (225: sword +2, physical 4%), Gnome Shield (200: physical 6%, energy 8%, shielding +2); with Prismatic Armor, Zaoan Helmet, Draken Boots, Foxtail Amulet and Butterfly Ring.
- **Cheap:** Shiny Blade, Prismatic Armor, Prismatic Shield, Zaoan Helmet, Zaoan Legs, Draken Boots.
- **Impact:** Shiny Blade to Cobra Sword is about +7% damage at level 250 (sword 98); Fabulous Legs add about 1.8% more.

Best safe XP: Hero Fortress (1.74M). Best safe profit: Iksupan (856k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (10%) | Light (63%) | 1.74M | 917k | 263k | 655k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (22%) | Light (71%) | 1.46M | 1.14M | 282k | 856k | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (6%) | Light (43%) | 1.34M | 685k | 234k | 452k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (18%) | Light (74%) | 1.25M | 549k | 199k | 350k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (35%) | Too heavy (180%) | 1.24M | 804k | 470k | 334k | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (80%) | Too heavy (399%) | 2.76M | 1.71M | 821k | 887k | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (78%) | Too heavy (457%) | 2.55M | 1.26M | 907k | 355k | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (45%) | Too heavy (180%) | 2.31M | 963k | 443k | 520k | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (74%) | Too heavy (419%) | 2.10M | 1.28M | 871k | 409k | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 500k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (79%) | Too heavy (290%) | 1.78M | 885k | 646k | 239k | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (55%) | Too heavy (190%) | 1.76M | 1.33M | 463k | 872k | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (55%) | Too heavy (223%) | 1.27M | 760k | 565k | 195k | 3.1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (48%) | Heavy (129%) | 1.17M | 746k | 283k | 463k | 1.7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (70%) | Too heavy (341%) | 41k | 20k | 793k | -773k | 2.9 | Gazer Spectre 35%, Ripper Spectre 29%, Arachnophobica 22%; takes 36% of physical damage: an elemental weapon helps; most profit with pulls of up to 2: -538k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (144%) | Too heavy (733%) | 2.79M | 1.11M | 1.42M | -308k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -221k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (85%) | Too heavy (375%) | 1.66M | 561k | 805k | -244k | 3.0 | Sphinx 56%, Crypt Warden 44%; most profit one group at a time: -60k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (85%) | Too heavy (385%) | 1.27M | 611k | 840k | -229k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit one group at a time: -45k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (95%) | Too heavy (378%) | 1.15M | 514k | 801k | -286k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -118k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (144%) | Too heavy (548%) | 974k | 493k | 1.10M | -608k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -248k/h |

## Levels 300–350

**Gear**

- **Realistic (tested):** Falcon Longsword (300: two-handed, attack 56, sword +4, earth 10%, 2 slots), Lion Plate (270: sword +3, physical 6%, 2 slots), Cobra Hood (270: sword +1, physical 5%, 2 slots), Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring.
- **Cheap / safer:** Cobra Sword with a shield. The shield doubles Combat Mastery's damage reduction at low health and keeps Shield Bash and Shield Slam; the two-handed sword doubles its damage bonus (about +7% over a kill instead of +3.6%).
- **Impact:** Cobra Sword to Falcon Longsword is about +7% damage at level 350 (sword 101), before Combat Mastery's doubling. Lion Plate and Cobra Hood add sword +4 together (about +2.8%) and 11% physical protection.

Best safe XP: Asura Mirror (2.88M). Best safe profit: Iksupan (1.07M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (38%) | Too heavy (188%) | 2.88M | 1.20M | 483k | 719k | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (8%) | Light (66%) | 2.19M | 1.16M | 293k | 863k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (18%) | Light (73%) | 1.76M | 1.37M | 304k | 1.07M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (5%) | Light (44%) | 1.63M | 836k | 261k | 575k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (29%) | Too heavy (187%) | 1.58M | 1.03M | 513k | 512k | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (15%) | Light (73%) | 1.46M | 645k | 211k | 434k | 4.3 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (40%) | Heavy (134%) | 1.44M | 922k | 302k | 620k | 1.7 | Fury 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (66%) | Too heavy (407%) | 3.34M | 2.07M | 883k | 1.18M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (64%) | Too heavy (481%) | 3.22M | 1.60M | 1.01M | 588k | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (62%) | Too heavy (438%) | 2.64M | 1.61M | 964k | 645k | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 735k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (66%) | Too heavy (302%) | 2.24M | 1.11M | 709k | 401k | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (46%) | Too heavy (192%) | 2.13M | 1.62M | 491k | 1.13M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (70%) | Too heavy (394%) | 2.10M | 709k | 894k | -185k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit one group at a time: -20k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (71%) | Too heavy (402%) | 1.61M | 771k | 928k | -157k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit one group at a time: 2k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (45%) | Too heavy (232%) | 1.60M | 957k | 620k | 336k | 3.1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (79%) | Too heavy (397%) | 1.45M | 651k | 891k | -240k | 3.1 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -87k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (58%) | Too heavy (234%) | 51k | 25k | 442k | -417k | 2.7 | Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; takes 35% of physical damage: an elemental weapon helps; most profit one group at a time: -150k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (119%) | Too heavy (767%) | 3.48M | 1.39M | 1.58M | -192k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -140k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (120%) | Too heavy (572%) | 1.22M | 619k | 1.22M | -603k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -236k/h |

## Levels 350–400

**Gear**

- **Realistic (tested):** Falcon Longsword (300: two-handed, attack 56, sword +4, earth 10%, 2 slots), Lion Plate (270: sword +3, physical 6%, 2 slots), Cobra Hood (270: sword +1, physical 5%, 2 slots), Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring.
- **Cheap / safer:** Cobra Sword with a shield. The shield doubles Combat Mastery's damage reduction at low health and keeps Shield Bash and Shield Slam; the two-handed sword doubles its damage bonus (about +7% over a kill instead of +3.6%).
- **Impact:** Cobra Sword to Falcon Longsword is about +7% damage at level 350 (sword 101), before Combat Mastery's doubling. Lion Plate and Cobra Hood add sword +4 together (about +2.8%) and 11% physical protection.

Best safe XP: Asura Mirror (3.01M). Best safe profit: Were Lions (1.23M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (32%) | Too heavy (172%) | 3.01M | 1.25M | 465k | 787k | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (6%) | Light (60%) | 2.26M | 1.19M | 282k | 911k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Safe (39%) | Too heavy (179%) | 2.25M | 1.71M | 476k | 1.23M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (15%) | Light (66%) | 1.88M | 1.47M | 298k | 1.17M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (39%) | Too heavy (218%) | 1.72M | 1.03M | 616k | 414k | 3.1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (24%) | Too heavy (174%) | 1.69M | 1.10M | 503k | 598k | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (4%) | Light (38%) | 1.59M | 814k | 250k | 564k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (34%) | Heavy (129%) | 1.57M | 1.00M | 305k | 698k | 1.7 | Fury 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (13%) | Light (68%) | 1.55M | 682k | 209k | 473k | 4.3 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | Too heavy (397%) | 3.68M | 2.28M | 900k | 1.38M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (55%) | Too heavy (447%) | 3.41M | 1.69M | 991k | 695k | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (53%) | Too heavy (410%) | 2.82M | 1.71M | 954k | 760k | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 843k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (56%) | Too heavy (280%) | 2.36M | 1.17M | 692k | 477k | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (60%) | Too heavy (365%) | 2.22M | 749k | 876k | -127k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit one group at a time: 10k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (60%) | Too heavy (375%) | 1.72M | 824k | 914k | -90k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit one group at a time: 37k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Hard (67%) | Too heavy (370%) | 1.54M | 690k | 879k | -189k | 3.1 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -59k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (49%) | Too heavy (258%) | 107k | 54k | 600k | -547k | 2.7 | Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; takes 35% of physical damage: an elemental weapon helps; most profit one group at a time: -185k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (102%) | Too heavy (715%) | 3.71M | 1.48M | 1.56M | -81k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -60k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (102%) | Too heavy (538%) | 1.31M | 662k | 1.22M | -555k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage: an elemental weapon helps; most profit one group at a time: -209k/h |

## Levels 400–450

**Gear**

- **Realistic (the model's 500+ knight):** Falcon Plate (300: physical 12%, shielding +4), Falcon Greaves (300: sword +3, physical 7%, ice 7%), Cobra Hood, Depth Calcei (150: physical 5%), Foxtail Amulet, Falcon Shield (300: physical 6%, fire 10%), and an elemental sword matched to the hunt: Gnome Sword (energy), Summerblade (fire), Winterblade (ice), Lion Longsword (earth). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; add Falcon Greaves first (sword +3 and 7% physical in one slot).
- **Impact:** the box numbers from 500 on assume this set; Falcon Plate, Greaves and Shield alone take about a quarter off physical damage.

Best safe XP: Asura Mirror (3.20M). Best safe profit: Were Lions (1.31M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (28%) | Too heavy (165%) | 3.20M | 1.33M | 458k | 874k | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (49%) | Too heavy (367%) | 3.78M | 2.34M | 868k | 1.47M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (48%) | Too heavy (422%) | 3.60M | 1.78M | 982k | 799k | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (74%) | Too heavy (468%) | 3.39M | 2.01M | 1.15M | 861k | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (46%) | Too heavy (383%) | 2.94M | 1.79M | 937k | 852k | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 933k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (50%) | Too heavy (340%) | 2.73M | 1.37M | 837k | 534k | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (59%) | Too heavy (326%) | 2.50M | 1.19M | 833k | 360k | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (49%) | Too heavy (263%) | 2.47M | 1.23M | 680k | 545k | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (46%) | Too heavy (347%) | 2.23M | 1.35M | 823k | 527k | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (67%) | Too heavy (427%) | 2.05M | 1.14M | 1.02M | 120k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (70%) | Too heavy (371%) | 1.73M | 1.06M | 877k | 186k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (54%) | Too heavy (327%) | 1.63M | 1.11M | 852k | 261k | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (76%) | Too heavy (579%) | 1.62M | 924k | 1.37M | -446k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: -178k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (51%) | Too heavy (208%) | 1.54M | 928k | 521k | 407k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (73%) | Too heavy (288%) | 1.38M | 833k | 683k | 150k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (86%) | Too heavy (460%) | 2.15M | 1.24M | 1.07M | 172k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (83%) | Too heavy (519%) | 1.74M | 1.14M | 1.22M | -82k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit one group at a time: 51k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realistic (the model's 500+ knight):** Falcon Plate (300: physical 12%, shielding +4), Falcon Greaves (300: sword +3, physical 7%, ice 7%), Cobra Hood, Depth Calcei (150: physical 5%), Foxtail Amulet, Falcon Shield (300: physical 6%, fire 10%), and an elemental sword matched to the hunt: Gnome Sword (energy), Summerblade (fire), Winterblade (ice), Lion Longsword (earth). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; add Falcon Greaves first (sword +3 and 7% physical in one slot).
- **Impact:** the box numbers from 500 on assume this set; Falcon Plate, Greaves and Shield alone take about a quarter off physical damage.

Best safe XP: Asura Mirror (3.31M). Best safe profit: Were Lions (1.42M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (24%) | Too heavy (154%) | 3.31M | 1.38M | 440k | 940k | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (40%) | Too heavy (326%) | 2.32M | 1.40M | 810k | 595k | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (79%) | Too heavy (629%) | 4.01M | 1.60M | 1.53M | 75k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (44%) | Too heavy (341%) | 3.88M | 2.40M | 842k | 1.56M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (42%) | Too heavy (395%) | 3.73M | 1.84M | 960k | 885k | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (65%) | Too heavy (440%) | 3.53M | 2.09M | 1.14M | 957k | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (41%) | Too heavy (361%) | 3.06M | 1.86M | 922k | 942k | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.01M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (44%) | Too heavy (318%) | 2.83M | 1.42M | 819k | 601k | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (52%) | Too heavy (307%) | 2.61M | 1.24M | 822k | 422k | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (76%) | Too heavy (434%) | 2.25M | 1.30M | 1.06M | 237k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (59%) | Too heavy (403%) | 2.14M | 1.19M | 1.01M | 179k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (74%) | Too heavy (491%) | 1.82M | 1.19M | 1.21M | -22k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit one group at a time: 81k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (62%) | Too heavy (349%) | 1.80M | 1.11M | 862k | 247k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (68%) | Too heavy (548%) | 1.71M | 976k | 1.36M | -389k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: -147k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (47%) | Too heavy (306%) | 1.70M | 1.16M | 837k | 320k | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (46%) | Too heavy (196%) | 1.61M | 970k | 512k | 458k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (65%) | Too heavy (272%) | 1.45M | 874k | 676k | 198k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realistic (the model's 500+ knight):** Falcon Plate (300: physical 12%, shielding +4), Falcon Greaves (300: sword +3, physical 7%, ice 7%), Cobra Hood, Depth Calcei (150: physical 5%), Foxtail Amulet, Falcon Shield (300: physical 6%, fire 10%), and an elemental sword matched to the hunt: Gnome Sword (energy), Summerblade (fire), Winterblade (ice), Lion Longsword (earth). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; add Falcon Greaves first (sword +3 and 7% physical in one slot).
- **Impact:** the box numbers from 500 on assume this set; Falcon Plate, Greaves and Shield alone take about a quarter off physical damage.

Best safe XP: Winter Court (4.51M). Best safe profit: Were Hyenas (2.02M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (33%) | Too heavy (305%) | 4.51M | 2.23M | 826k | 1.41M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (38%) | Too heavy (276%) | 4.44M | 2.75M | 727k | 2.02M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (19%) | Heavy (118%) | 3.84M | 1.60M | 357k | 1.24M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | Too heavy (272%) | 3.55M | 2.16M | 775k | 1.38M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | Too heavy (244%) | 3.41M | 1.71M | 704k | 1.00M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (32%) | Too heavy (251%) | 2.73M | 1.65M | 697k | 953k | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (36%) | Too heavy (233%) | 2.10M | 1.43M | 718k | 713k | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (35%) | Heavy (148%) | 1.92M | 1.16M | 437k | 722k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (64%) | Too heavy (497%) | 4.69M | 1.87M | 1.34M | 533k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (56%) | Too heavy (357%) | 4.11M | 2.44M | 1.02M | 1.42M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (41%) | Too heavy (233%) | 3.05M | 1.46M | 701k | 754k | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (60%) | Too heavy (335%) | 2.69M | 1.55M | 922k | 626k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (47%) | Too heavy (315%) | 2.51M | 1.40M | 889k | 509k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (50%) | Too heavy (275%) | 2.21M | 1.36M | 762k | 596k | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (59%) | Too heavy (384%) | 2.15M | 1.41M | 1.07M | 340k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (50%) | Too heavy (406%) | 2.11M | 1.21M | 1.15M | 55k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: 106k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (53%) | Too heavy (220%) | 1.76M | 1.06M | 611k | 452k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realistic (the model's 500+ knight):** Falcon Plate (300: physical 12%, shielding +4), Falcon Greaves (300: sword +3, physical 7%, ice 7%), Cobra Hood, Depth Calcei (150: physical 5%), Foxtail Amulet, Falcon Shield (300: physical 6%, fire 10%), and an elemental sword matched to the hunt: Gnome Sword (energy), Summerblade (fire), Winterblade (ice), Lion Longsword (earth). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; add Falcon Greaves first (sword +3 and 7% physical in one slot).
- **Impact:** the box numbers from 500 on assume this set; Falcon Plate, Greaves and Shield alone take about a quarter off physical damage.

Best safe XP: Winter Court (4.63M). Best safe profit: Were Hyenas (2.11M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | Too heavy (288%) | 4.63M | 2.29M | 809k | 1.48M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (34%) | Too heavy (261%) | 4.55M | 2.81M | 704k | 2.11M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (17%) | Heavy (114%) | 4.03M | 1.68M | 346k | 1.33M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (29%) | Too heavy (259%) | 3.67M | 2.23M | 763k | 1.47M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (31%) | Too heavy (233%) | 3.52M | 1.77M | 692k | 1.07M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (37%) | Too heavy (223%) | 3.16M | 1.51M | 692k | 813k | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (29%) | Too heavy (237%) | 2.79M | 1.69M | 683k | 1.01M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (33%) | Too heavy (222%) | 2.16M | 1.48M | 707k | 769k | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (32%) | Heavy (141%) | 1.98M | 1.20M | 428k | 770k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (58%) | Too heavy (483%) | 4.94M | 1.97M | 1.36M | 617k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | Too heavy (340%) | 4.25M | 2.52M | 1.01M | 1.51M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (55%) | Too heavy (318%) | 2.77M | 1.60M | 911k | 685k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (43%) | Too heavy (299%) | 2.57M | 1.43M | 873k | 561k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (45%) | Too heavy (260%) | 2.26M | 1.39M | 745k | 647k | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (53%) | Too heavy (364%) | 2.20M | 1.44M | 1.05M | 393k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (46%) | Too heavy (386%) | 2.18M | 1.25M | 1.14M | 110k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; most profit one group at a time: 140k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (48%) | Too heavy (209%) | 1.82M | 1.09M | 600k | 494k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), with Forge tiers (each tier adds onslaught, ruse or momentum). Better pieces exist, but the model stops at the Falcon set.

Best safe XP: Winter Court (4.77M). Best safe profit: Were Hyenas (2.23M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (27%) | Too heavy (275%) | 4.77M | 2.36M | 793k | 1.57M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (31%) | Too heavy (252%) | 4.72M | 2.92M | 688k | 2.23M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (16%) | Heavy (105%) | 4.03M | 1.68M | 324k | 1.35M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (26%) | Too heavy (249%) | 3.82M | 2.32M | 756k | 1.57M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (29%) | Too heavy (221%) | 3.61M | 1.81M | 678k | 1.13M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (34%) | Too heavy (212%) | 3.24M | 1.55M | 680k | 866k | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (27%) | Too heavy (227%) | 2.89M | 1.75M | 675k | 1.07M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (39%) | Too heavy (286%) | 2.65M | 1.48M | 865k | 616k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (30%) | Too heavy (211%) | 2.23M | 1.52M | 695k | 824k | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (29%) | Heavy (134%) | 2.04M | 1.23M | 417k | 812k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (53%) | Too heavy (455%) | 5.01M | 2.00M | 1.32M | 675k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (46%) | Too heavy (323%) | 4.36M | 2.59M | 993k | 1.59M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (50%) | Too heavy (304%) | 2.86M | 1.64M | 900k | 744k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (41%) | Too heavy (249%) | 2.35M | 1.44M | 738k | 704k | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (49%) | Too heavy (348%) | 2.27M | 1.49M | 1.04M | 448k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (42%) | Too heavy (368%) | 2.25M | 1.29M | 1.12M | 163k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (44%) | Too heavy (200%) | 1.88M | 1.13M | 592k | 538k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), with Forge tiers (each tier adds onslaught, ruse or momentum). Better pieces exist, but the model stops at the Falcon set.

Best safe XP: Winter Court (4.93M). Best safe profit: Were Hyenas (2.36M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (25%) | Too heavy (263%) | 4.93M | 2.44M | 780k | 1.66M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (29%) | Too heavy (243%) | 4.90M | 3.03M | 670k | 2.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (14%) | Heavy (100%) | 4.15M | 1.73M | 309k | 1.42M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (24%) | Too heavy (233%) | 3.85M | 2.35M | 729k | 1.62M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (26%) | Too heavy (212%) | 3.73M | 1.87M | 665k | 1.21M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (31%) | Too heavy (203%) | 3.34M | 1.59M | 670k | 924k | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (24%) | Too heavy (218%) | 3.00M | 1.82M | 667k | 1.15M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (36%) | Too heavy (273%) | 2.73M | 1.52M | 852k | 672k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (38%) | Too heavy (236%) | 2.40M | 1.47M | 720k | 755k | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (38%) | Too heavy (352%) | 2.34M | 1.34M | 1.12M | 220k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (27%) | Too heavy (202%) | 2.31M | 1.57M | 685k | 888k | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (27%) | Heavy (128%) | 2.10M | 1.27M | 409k | 862k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (40%) | Too heavy (191%) | 1.94M | 1.17M | 582k | 584k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (49%) | Too heavy (431%) | 5.11M | 2.04M | 1.30M | 742k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (42%) | Too heavy (309%) | 4.50M | 2.67M | 979k | 1.69M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (46%) | Too heavy (290%) | 2.94M | 1.69M | 889k | 806k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (45%) | Too heavy (330%) | 2.32M | 1.52M | 1.02M | 501k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), with Forge tiers (each tier adds onslaught, ruse or momentum). Better pieces exist, but the model stops at the Falcon set.

Best safe XP: Were Hyenas (5.10M). Best safe profit: Were Hyenas (2.50M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (27%) | Too heavy (235%) | 5.10M | 3.16M | 653k | 2.50M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (23%) | Too heavy (247%) | 4.97M | 2.46M | 752k | 1.71M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (39%) | Too heavy (294%) | 4.60M | 2.73M | 962k | 1.77M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (13%) | Heavy (95%) | 4.21M | 1.75M | 306k | 1.45M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (22%) | Too heavy (227%) | 4.03M | 2.45M | 725k | 1.72M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (24%) | Too heavy (201%) | 3.81M | 1.91M | 650k | 1.26M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (29%) | Too heavy (194%) | 3.44M | 1.64M | 658k | 980k | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (23%) | Too heavy (207%) | 3.05M | 1.85M | 649k | 1.20M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (33%) | Too heavy (262%) | 2.81M | 1.57M | 842k | 728k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (35%) | Too heavy (229%) | 2.50M | 1.54M | 717k | 819k | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (36%) | Too heavy (337%) | 2.41M | 1.38M | 1.10M | 273k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (25%) | Too heavy (192%) | 2.35M | 1.60M | 669k | 936k | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (25%) | Heavy (123%) | 2.17M | 1.31M | 400k | 908k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (37%) | Too heavy (184%) | 2.00M | 1.20M | 573k | 630k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (45%) | Too heavy (415%) | 5.28M | 2.11M | 1.29M | 817k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (43%) | Too heavy (279%) | 3.04M | 1.75M | 882k | 869k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (41%) | Too heavy (319%) | 2.41M | 1.58M | 1.02M | 561k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), with Forge tiers (each tier adds onslaught, ruse or momentum). Better pieces exist, but the model stops at the Falcon set.

Best safe XP: Were Hyenas (5.21M). Best safe profit: Were Hyenas (2.60M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (25%) | Too heavy (225%) | 5.21M | 3.23M | 627k | 2.60M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (22%) | Too heavy (240%) | 5.18M | 2.56M | 744k | 1.82M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (37%) | Too heavy (285%) | 4.77M | 2.83M | 955k | 1.87M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (12%) | Heavy (92%) | 4.38M | 1.83M | 302k | 1.52M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (21%) | Too heavy (217%) | 4.14M | 2.52M | 710k | 1.81M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (23%) | Too heavy (193%) | 3.92M | 1.97M | 636k | 1.33M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (27%) | Too heavy (187%) | 3.54M | 1.69M | 647k | 1.04M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (21%) | Too heavy (200%) | 3.17M | 1.92M | 643k | 1.27M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Safe (40%) | Too heavy (268%) | 3.14M | 1.81M | 874k | 934k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Safe (31%) | Too heavy (251%) | 2.89M | 1.61M | 829k | 781k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Safe (33%) | Too heavy (217%) | 2.54M | 1.56M | 698k | 866k | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Safe (33%) | Too heavy (323%) | 2.49M | 1.42M | 1.09M | 330k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Safe (39%) | Too heavy (304%) | 2.46M | 1.61M | 998k | 613k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Safe (24%) | Too heavy (186%) | 2.45M | 1.67M | 662k | 1.01M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (23%) | Heavy (117%) | 2.22M | 1.34M | 389k | 951k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Safe (35%) | Too heavy (176%) | 2.05M | 1.24M | 562k | 676k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (42%) | Too heavy (399%) | 5.44M | 2.17M | 1.28M | 889k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Nagas (5.59M). Best safe profit: Were Hyenas (2.66M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (40%) | Too heavy (384%) | 5.59M | 2.23M | 1.27M | 965k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (20%) | Too heavy (230%) | 5.33M | 2.64M | 728k | 1.91M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (23%) | Too heavy (212%) | 5.26M | 3.25M | 596k | 2.66M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (34%) | Too heavy (272%) | 4.88M | 2.89M | 936k | 1.96M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (12%) | Heavy (90%) | 4.57M | 1.91M | 302k | 1.60M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (68%) | Too heavy (694%) | 4.73M | 2.89M | 2.24M | 654k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (61%) | Too heavy (785%) | 3.96M | 2.31M | 2.52M | -213k | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 3k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (83%) | Too heavy (812%) | 3.94M | 2.50M | 2.64M | -141k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -6k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (136%) | Too heavy (1215%) | 3.52M | 1.88M | 3.92M | -2.05M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -758k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (108%) | Too heavy (861%) | 3.47M | 2.35M | 2.75M | -400k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -105k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (125%) | Too heavy (1060%) | 3.15M | 2.51M | 3.42M | -916k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -373k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (101%) | Too heavy (870%) | 3.13M | 1.59M | 2.81M | -1.22M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -343k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (115%) | Too heavy (954%) | 3.10M | 1.95M | 3.06M | -1.11M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -399k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (81%) | Too heavy (505%) | 2.76M | 446k | 1.68M | -1.23M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -446k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (111%) | Too heavy (1038%) | 2.21M | 1.22M | 3.38M | -2.17M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -784k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Nagas (5.71M). Best safe profit: Were Hyenas (2.70M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (37%) | Too heavy (368%) | 5.71M | 2.28M | 1.25M | 1.03M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (19%) | Too heavy (220%) | 5.43M | 2.69M | 709k | 1.98M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (22%) | Too heavy (200%) | 5.27M | 3.26M | 564k | 2.70M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (32%) | Too heavy (261%) | 4.98M | 2.96M | 920k | 2.04M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (11%) | Heavy (87%) | 4.73M | 1.97M | 299k | 1.67M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (64%) | Too heavy (666%) | 4.83M | 2.96M | 2.22M | 734k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (58%) | Too heavy (752%) | 4.04M | 2.35M | 2.50M | -144k | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 40k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (78%) | Too heavy (778%) | 4.02M | 2.55M | 2.62M | -69k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 38k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (76%) | Too heavy (488%) | 2.83M | 457k | 1.67M | -1.21M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -437k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (128%) | Too heavy (1172%) | 3.62M | 1.93M | 3.92M | -1.99M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -726k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (102%) | Too heavy (829%) | 3.56M | 2.41M | 2.74M | -329k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -62k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (118%) | Too heavy (1024%) | 3.24M | 2.58M | 3.42M | -843k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -330k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (95%) | Too heavy (839%) | 3.22M | 1.63M | 2.81M | -1.17M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -314k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (108%) | Too heavy (914%) | 3.17M | 2.00M | 3.04M | -1.04M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -367k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (104%) | Too heavy (999%) | 2.26M | 1.25M | 3.37M | -2.12M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -756k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Nagas (5.96M). Best safe profit: Were Hyenas (2.66M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (35%) | Too heavy (356%) | 5.96M | 2.38M | 1.24M | 1.14M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (18%) | Too heavy (219%) | 5.75M | 2.85M | 725k | 2.12M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (20%) | Too heavy (184%) | 5.17M | 3.20M | 539k | 2.66M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (30%) | Too heavy (251%) | 5.16M | 3.06M | 911k | 2.15M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (10%) | Heavy (80%) | 4.64M | 1.93M | 283k | 1.65M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (60%) | Too heavy (636%) | 4.96M | 3.03M | 2.19M | 838k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (54%) | Too heavy (731%) | 4.19M | 2.45M | 2.51M | -63k | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 82k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (73%) | Too heavy (748%) | 4.15M | 2.64M | 2.60M | 35k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 96k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (72%) | Too heavy (468%) | 2.92M | 470k | 1.65M | -1.18M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -419k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (121%) | Too heavy (1124%) | 3.70M | 1.97M | 3.89M | -1.92M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -689k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (96%) | Too heavy (798%) | 3.67M | 2.48M | 2.72M | -239k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -11k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (111%) | Too heavy (982%) | 3.34M | 2.65M | 3.39M | -735k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -273k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (90%) | Too heavy (805%) | 3.29M | 1.67M | 2.78M | -1.11M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -286k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (102%) | Too heavy (888%) | 3.28M | 2.07M | 3.05M | -981k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -335k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (98%) | Too heavy (965%) | 2.33M | 1.28M | 3.37M | -2.08M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -737k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Nagas (6.14M). Best safe profit: Were Hyenas (2.77M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (33%) | Too heavy (345%) | 6.14M | 2.45M | 1.23M | 1.22M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (17%) | Too heavy (211%) | 5.89M | 2.92M | 709k | 2.21M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (19%) | Too heavy (178%) | 5.32M | 3.29M | 520k | 2.77M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (29%) | Too heavy (241%) | 5.26M | 3.12M | 893k | 2.23M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (10%) | Heavy (76%) | 4.69M | 1.95M | 279k | 1.67M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (57%) | Too heavy (617%) | 5.11M | 3.12M | 2.19M | 933k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (51%) | Too heavy (705%) | 4.31M | 2.51M | 2.50M | 13k | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 122k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (70%) | Too heavy (720%) | 4.25M | 2.70M | 2.58M | 114k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 4: 157k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (68%) | Too heavy (453%) | 2.99M | 483k | 1.65M | -1.16M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -403k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (114%) | Too heavy (1091%) | 3.83M | 2.04M | 3.90M | -1.86M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -659k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (91%) | Too heavy (771%) | 3.78M | 2.55M | 2.71M | -160k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 35k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (105%) | Too heavy (947%) | 3.42M | 2.72M | 3.37M | -651k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -226k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (85%) | Too heavy (777%) | 3.39M | 1.72M | 2.77M | -1.05M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -257k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (97%) | Too heavy (854%) | 3.36M | 2.12M | 3.02M | -908k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -299k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (93%) | Too heavy (931%) | 2.39M | 1.32M | 3.35M | -2.03M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -707k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield and an elemental sword matched to the hunt, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Nagas (6.19M). Best safe profit: Were Hyenas (2.83M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Safe (31%) | Too heavy (327%) | 6.19M | 2.47M | 1.20M | 1.27M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (16%) | Too heavy (201%) | 5.98M | 2.96M | 687k | 2.28M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (27%) | Too heavy (235%) | 5.47M | 3.24M | 890k | 2.35M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (18%) | Too heavy (169%) | 5.36M | 3.32M | 490k | 2.83M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (9%) | Light (71%) | 4.69M | 1.95M | 276k | 1.68M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Hard (54%) | Too heavy (596%) | 5.25M | 3.21M | 2.18M | 1.03M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (49%) | Too heavy (683%) | 4.43M | 2.58M | 2.49M | 92k | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 164k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Hard (66%) | Too heavy (696%) | 4.36M | 2.77M | 2.57M | 195k | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit with pulls of up to 4: 231k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Hard (65%) | Too heavy (437%) | 3.06M | 494k | 1.63M | -1.14M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -386k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (109%) | Too heavy (1049%) | 3.91M | 2.09M | 3.87M | -1.78M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit one group at a time: -623k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (86%) | Too heavy (744%) | 3.88M | 2.62M | 2.70M | -80k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 83k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (100%) | Too heavy (921%) | 3.54M | 2.81M | 3.38M | -569k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -181k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (81%) | Too heavy (752%) | 3.48M | 1.77M | 2.76M | -996k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -229k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (92%) | Too heavy (827%) | 3.46M | 2.18M | 3.02M | -838k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -263k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (88%) | Too heavy (901%) | 2.46M | 1.36M | 3.34M | -1.99M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -679k/h |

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
