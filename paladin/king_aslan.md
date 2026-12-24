# King Aslan instanced hunts: paladin (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo paladin makes in each one, 50 levels at a time, with the same model as the [public guides](../game_mechanics.md#how-the-numbers-are-made), adapted to a paladin and calibrated on four tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical paladin handles safely: 50: 282k (Cyclop Edron); 100: 1.19M (Hero Fortress); 150: 1.85M (Hero Fortress); 200: 2.06M (Hero Fortress); 250: 2.35M (Iksupan); 300: 2.74M (Iksupan); 400: 4.67M (Asura Mirror); 500: 5.10M (Asura Mirror); 600: 6.77M (Winter Court); 800: 7.58M (Winter Court); 1000: 8.48M (Winter Court).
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

## The numbers in this guide
How the model works: [Game mechanics](../game_mechanics.md#how-the-numbers-are-made). What this guide adds:

- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical paladin: distance fighting on the public guides' skill path (97 at 200, 107 at 600, 115 at 1000), magic level 30 at 200, then about one level per 50 (35 at 400, 45 at 1000), the public estimates' paladin gear, the Wheel of Destiny's health, a rift bow with burst arrows (diamond arrows from 150) and no imbuements (as the tested hunts). The tested paladin had distance 90 and magic level 23 at about 201, below this path. Spell damage uses Canary's formulas (King Aslan runs on Canary); the Barrages, too new for Canary, use their TibiaWiki base power the same way, which matched the tested paladin's damage meter (Ethereal Barrage about 44% of the damage, arrows 37%, Divine Barrage 17%). Divine Caldera (the comparison above) uses its TibiaWiki base power (150) the same way; Canary's own Caldera formula reads weaker than the tested hunts showed. No Wheel spell augments. Area spells hit the whole pull; burst arrows hit about half the other monsters around you, diamond arrows nearly all.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) with 10 monsters (or as many as the spawns let you gather) on you (4 in melee, the rest from range, in the instance's usual mix): each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura gran san`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- **Steady** is the damage you take an hour against your strongest heal spell cast every second (100%: it heals non-stop just to keep up; above that, potions cover the rest). **Light** is up to 75%, **Heavy** up to 150%, **Too heavy** above: even the spell and a potion every second barely keep up.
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

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Composite Hornbow (50: attack +2, hit +2, 3 slots; 25k+), then Mycological Bow (105: attack +4, hit +4; 35–100k); Paladin Armor, Yalahari Leg Piece (80: distance +2, death 5%), Zaoan Helmet, Guardian Boots (70) or Draken Boots (80: speed +15), Gearwheel Chain (75), Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Bow or Elvish Bow, Paladin Armor, Zaoan Legs, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impact:** Bow to Composite Hornbow is about +7% auto attack damage at level 80 (distance 76, Burst Arrows); Mycological Bow about +13% at 100. Yalahari Leg Piece adds about +2.4%.

Best safe XP: Cyclop Edron (282k). Best safe profit: Cyclop Edron (65k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (33%) | Light (69%) | 282k | 86k | 21k | 65k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (66%) | Heavy (111%) | 468k | 240k | 35k | 205k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (48%) | Light (69%) | 425k | 305k | 23k | 282k | 3.5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (594%) | Too heavy (1062%) | 657k | 406k | 684k | -277k | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -191k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (155%) | Too heavy (235%) | 339k | 0 | 93k | -93k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -36k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (107%) | Too heavy (286%) | 272k | 143k | 135k | 8k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; most profit one group at a time: 36k/h |

No numbers here: Gazer Spectre.

## Levels 100–150

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Composite Hornbow (50: attack +2, hit +2, 3 slots; 25k+), then Mycological Bow (105: attack +4, hit +4; 35–100k); Paladin Armor, Yalahari Leg Piece (80: distance +2, death 5%), Zaoan Helmet, Guardian Boots (70) or Draken Boots (80: speed +15), Gearwheel Chain (75), Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Bow or Elvish Bow, Paladin Armor, Zaoan Legs, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impact:** Bow to Composite Hornbow is about +7% auto attack damage at level 80 (distance 76, Burst Arrows); Mycological Bow about +13% at 100. Yalahari Leg Piece adds about +2.4%.

Best safe XP: Hero Fortress (1.19M). Best safe profit: Stonerefiner (464k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (30%) | Light (39%) | 1.19M | 628k | 201k | 428k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (20%) | Light (16%) | 930k | 477k | 138k | 339k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (16%) | Light (8%) | 793k | 570k | 109k | 460k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (11%) | Light (7%) | 483k | 147k | 110k | 37k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (49%) | Light (43%) | 1.04M | 0 | 260k | -260k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -38k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (278%) | Too heavy (173%) | 2.33M | 1.44M | 449k | 993k | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (218%) | Too heavy (183%) | 218k | 115k | 532k | -417k | 2.2 | Gazer Spectre 100%; takes only 28% of physical and holy damage: kills go slower; most profit one group at a time: -394k/h |

## Levels 150–200

**Gear**

- **Realistic:** Rift Bow (120: attack +5, hit +3, 3 slots; ~45k) with Diamond Arrows from 150; Depth Lorica (150: distance +3, death 5%, 2 slots) or Prismatic Armor (120: physical 5%, speed +15), Prismatic Legs (150: distance +2, physical 3%), Zaoan Helmet, Dark Whispers (180: distance +2, 2 slots) when you find one, Guardian or Draken Boots, Foxtail Amulet (100: physical 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), The Curse Spreads mission), Butterfly Ring.
- **Cheap:** keep the Mycological Bow, Paladin Armor and Yalahari Leg Piece; Burst Arrows instead of Diamond.
- **Impact:** the arrows matter most. Diamond Arrows (attack 37, hit the 21 squares around the target) give about +16% Raw XP/h over Burst Arrows (attack 27, 3x3) in the Quara Grotto at 150 and +17% in the Forbidden Temple at 200. Mycological Bow to Rift Bow is only about +2%; Depth Lorica's distance +3 adds about +3.2%.

Best safe XP: Hero Fortress (1.85M). Best safe profit: Hero Fortress (587k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | Light (26%) | 1.85M | 977k | 390k | 587k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (28%) | Light (33%) | 1.42M | 0 | 427k | -427k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -266k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (22%) | Light (27%) | 1.30M | 636k | 375k | 260k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (13%) | Light (11%) | 1.19M | 608k | 336k | 272k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | Light (6%) | 1.06M | 764k | 315k | 449k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (7%) | Light (5%) | 653k | 199k | 314k | -115k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (119%) | Light (70%) | 2.17M | 1.65M | 489k | 1.16M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (195%) | Heavy (92%) | 990k | 534k | 462k | 72k | 3.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (264%) | Too heavy (240%) | 293k | 88k | 990k | -902k | 3.9 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower; most profit one group at a time: -677k/h |

## Levels 200–250

**Gear**

- **Realistic:** Living Vine Bow (220: attack +5, hit +5, distance +1) or Bow of Cataclysm (250: attack +6, distance +1), then Lion Longbow (270: attack +6, hit +6, distance +1, ice 5%); Depth Lorica, Lion Spangenhelm (230: distance +2, physical 3%, 2 slots), Prismatic Legs, Winged Boots (220: distance +1, speed +15, earth 7%), Foxtail Amulet, Butterfly Ring.
- **Cheap:** Rift Bow, Prismatic Armor, Prismatic Legs, Zaoan Helmet, Guardian Boots, Foxtail Amulet.
- **Impact:** Rift Bow to Lion Longbow is about +3% auto attack damage at level 250 (distance 98, Diamond Arrows); Lion Spangenhelm and Winged Boots add distance +3 together (about +2.7%), which also feeds Ethereal Barrage and exori con.

Best safe XP: Hero Fortress (2.06M). Best safe profit: Hero Fortress (701k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (14%) | Light (21%) | 2.06M | 1.09M | 386k | 701k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (21%) | Light (27%) | 1.86M | 0 | 452k | -452k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -266k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (17%) | Light (22%) | 1.39M | 678k | 362k | 316k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (10%) | Light (9%) | 1.20M | 615k | 333k | 283k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (8%) | Light (4%) | 1.04M | 747k | 312k | 435k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (5%) | Light (3%) | 644k | 196k | 303k | -106k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (86%) | Light (59%) | 2.47M | 1.88M | 486k | 1.39M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (143%) | Heavy (79%) | 1.19M | 644k | 464k | 180k | 3.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (195%) | Too heavy (204%) | 482k | 145k | 923k | -778k | 3.9 | Burster Spectre 100%; takes only 15% of physical and holy damage: kills go slower; most profit one group at a time: -631k/h |

## Levels 250–300

**Gear**

- **Realistic:** Living Vine Bow (220: attack +5, hit +5, distance +1) or Bow of Cataclysm (250: attack +6, distance +1), then Lion Longbow (270: attack +6, hit +6, distance +1, ice 5%); Depth Lorica, Lion Spangenhelm (230: distance +2, physical 3%, 2 slots), Prismatic Legs, Winged Boots (220: distance +1, speed +15, earth 7%), Foxtail Amulet, Butterfly Ring.
- **Cheap:** Rift Bow, Prismatic Armor, Prismatic Legs, Zaoan Helmet, Guardian Boots, Foxtail Amulet.
- **Impact:** Rift Bow to Lion Longbow is about +3% auto attack damage at level 250 (distance 98, Diamond Arrows); Lion Spangenhelm and Winged Boots add distance +3 together (about +2.7%), which also feeds Ethereal Barrage and exori con.

Best safe XP: Iksupan (2.35M). Best safe profit: Iksupan (1.42M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (21%) | Light (24%) | 2.35M | 1.83M | 408k | 1.42M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | Light (21%) | 2.26M | 1.19M | 391k | 802k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (17%) | Light (28%) | 1.68M | 0 | 426k | -426k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -269k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (14%) | Light (21%) | 1.54M | 750k | 364k | 386k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (8%) | Light (8%) | 1.32M | 676k | 341k | 335k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (53%) | Light (56%) | 3.58M | 1.49M | 478k | 1.01M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (67%) | Light (60%) | 2.85M | 2.17M | 504k | 1.66M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (67%) | Heavy (76%) | 2.28M | 1.37M | 551k | 818k | 3.1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (51%) | Light (69%) | 2.22M | 1.45M | 540k | 905k | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (57%) | Light (52%) | 1.68M | 1.07M | 439k | 635k | 1.7 | Fury 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (198%) | Too heavy (198%) | 4.86M | 1.94M | 891k | 1.05M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (101%) | Heavy (131%) | 4.34M | 2.15M | 662k | 1.48M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (96%) | Heavy (97%) | 3.64M | 2.22M | 561k | 1.66M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (111%) | Heavy (133%) | 2.84M | 957k | 700k | 257k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (103%) | Heavy (99%) | 2.81M | 1.40M | 600k | 796k | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (112%) | Heavy (130%) | 2.23M | 1.07M | 697k | 371k | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (199%) | Too heavy (172%) | 2.14M | 1.08M | 751k | 329k | 3.1 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (128%) | Heavy (119%) | 1.93M | 864k | 614k | 250k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (89%) | Heavy (117%) | 904k | 425k | 647k | -223k | 2.9 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 21%; takes only 41% of physical and holy damage: kills go slower |

## Levels 300–350

**Gear**

- **Realistic:** Falcon Bow (300: attack +6, hit +5, distance +2, fire 5%) when you can, Falcon Coif (300: distance +2, physical 3%, fire 10%, 2 slots), Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Cheap:** Lion Longbow (close to the Falcon Bow), Depth Lorica, Lion Spangenhelm, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** Lion Longbow to Falcon Bow is only distance +1, about +0.6% at level 350; spend on Precision and Strike first.

Best safe XP: Iksupan (2.74M). Best safe profit: Iksupan (1.71M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (18%) | Light (25%) | 2.74M | 2.14M | 422k | 1.71M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (10%) | Light (21%) | 2.61M | 1.37M | 407k | 967k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (14%) | Light (29%) | 2.52M | 0 | 500k | -500k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -275k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (15%) | Light (21%) | 1.80M | 793k | 350k | 442k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (7%) | Light (8%) | 1.42M | 728k | 347k | 381k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (79%) | Heavy (104%) | 4.42M | 2.69M | 599k | 2.09M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (44%) | Light (59%) | 4.18M | 1.74M | 504k | 1.24M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (56%) | Light (62%) | 3.31M | 2.52M | 531k | 1.99M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (55%) | Heavy (82%) | 2.81M | 1.68M | 593k | 1.09M | 3.1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (42%) | Light (75%) | 2.76M | 1.79M | 580k | 1.21M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (47%) | Light (58%) | 2.07M | 1.32M | 469k | 856k | 1.7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (74%) | Heavy (126%) | 1.23M | 576k | 696k | -120k | 2.9 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 21%; takes only 41% of physical and holy damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (165%) | Too heavy (211%) | 5.86M | 2.34M | 922k | 1.42M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (83%) | Heavy (141%) | 5.26M | 2.60M | 712k | 1.89M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (92%) | Heavy (144%) | 3.48M | 1.17M | 763k | 411k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (86%) | Heavy (107%) | 3.42M | 1.70M | 646k | 1.05M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (93%) | Heavy (140%) | 2.73M | 1.31M | 757k | 551k | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (166%) | Too heavy (188%) | 2.70M | 1.37M | 817k | 550k | 3.1 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (106%) | Heavy (130%) | 2.38M | 1.07M | 664k | 405k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

**Gear**

- **Realistic:** Falcon Bow (300: attack +6, hit +5, distance +2, fire 5%) when you can, Falcon Coif (300: distance +2, physical 3%, fire 10%, 2 slots), Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Cheap:** Lion Longbow (close to the Falcon Bow), Depth Lorica, Lion Spangenhelm, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** Lion Longbow to Falcon Bow is only distance +1, about +0.6% at level 350; spend on Precision and Strike first.

Best safe XP: Asura Mirror (4.50M). Best safe profit: Iksupan (1.74M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | Light (57%) | 4.50M | 1.88M | 505k | 1.37M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Safe (35%) | Light (71%) | 2.93M | 1.91M | 575k | 1.33M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (15%) | Light (23%) | 2.77M | 2.16M | 416k | 1.74M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (12%) | Light (29%) | 2.74M | 0 | 498k | -498k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -274k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (8%) | Light (20%) | 2.65M | 1.40M | 402k | 998k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Safe (39%) | Light (53%) | 2.10M | 1.34M | 461k | 879k | 1.7 | Fury 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (71%) | Heavy (133%) | 5.55M | 2.75M | 706k | 2.04M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (74%) | Heavy (99%) | 5.23M | 3.23M | 627k | 2.61M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (68%) | Heavy (99%) | 4.69M | 2.85M | 597k | 2.26M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (79%) | Heavy (137%) | 3.68M | 1.24M | 758k | 483k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (73%) | Heavy (102%) | 3.64M | 1.81M | 644k | 1.16M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (47%) | Light (58%) | 3.45M | 2.62M | 520k | 2.10M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (47%) | Heavy (80%) | 3.04M | 1.82M | 595k | 1.23M | 3.1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (79%) | Heavy (134%) | 2.91M | 1.40M | 754k | 643k | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Hard (80%) | Heavy (83%) | 1.89M | 1.02M | 518k | 502k | 3.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (63%) | Heavy (121%) | 1.33M | 626k | 695k | -69k | 2.9 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 21%; takes only 41% of physical and holy damage: kills go slower |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (141%) | Too heavy (201%) | 6.21M | 2.48M | 902k | 1.58M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (142%) | Too heavy (180%) | 2.87M | 1.45M | 814k | 639k | 3.1 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 59% of physical and holy damage: kills go slower |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (90%) | Heavy (125%) | 2.56M | 1.15M | 665k | 484k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 400–450

**Gear**

- **Realistic:** the Falcon pieces (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, physical 7%) as gold allows; Depth Lorica or Gnome Armor (200: distance +3, energy 8%, physical 4%), Winged Boots, Foxtail Amulet. Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every distance point and protection on top is extra.

Best safe XP: Asura Mirror (4.67M). Best safe profit: Iksupan (1.75M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (32%) | Light (54%) | 4.67M | 1.95M | 501k | 1.45M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (62%) | Heavy (128%) | 5.83M | 2.89M | 705k | 2.18M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (64%) | Heavy (96%) | 5.50M | 3.41M | 620k | 2.79M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (59%) | Heavy (95%) | 4.91M | 2.99M | 596k | 2.39M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (65%) | Heavy (110%) | 4.65M | 2.34M | 654k | 1.68M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (77%) | Heavy (112%) | 4.65M | 2.22M | 688k | 1.53M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (68%) | Heavy (132%) | 3.86M | 1.30M | 756k | 546k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (58%) | Heavy (119%) | 3.72M | 2.25M | 647k | 1.60M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (67%) | Heavy (88%) | 2.17M | 1.31M | 584k | 727k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (103%) | Too heavy (151%) | 5.61M | 3.33M | 792k | 2.54M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (119%) | Too heavy (176%) | 3.76M | 2.16M | 829k | 1.34M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (93%) | Too heavy (153%) | 3.64M | 2.03M | 779k | 1.25M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (103%) | Too heavy (213%) | 3.14M | 1.79M | 954k | 839k | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (114%) | Too heavy (183%) | 3.11M | 2.04M | 868k | 1.17M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (94%) | Heavy (135%) | 3.00M | 1.85M | 692k | 1.15M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (96%) | Heavy (121%) | 2.96M | 2.02M | 710k | 1.31M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (99%) | Heavy (114%) | 2.26M | 1.36M | 640k | 724k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realistic:** the Falcon pieces (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, physical 7%) as gold allows; Depth Lorica or Gnome Armor (200: distance +3, energy 8%, physical 4%), Winged Boots, Foxtail Amulet. Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every distance point and protection on top is extra.

Best safe XP: Asura Mirror (4.76M). Best safe profit: Were Lions (2.25M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (28%) | Light (51%) | 4.76M | 1.98M | 499k | 1.48M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (54%) | Heavy (122%) | 6.02M | 2.98M | 700k | 2.28M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | Heavy (89%) | 5.50M | 3.41M | 610k | 2.80M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (52%) | Heavy (94%) | 5.14M | 3.13M | 604k | 2.53M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (57%) | Heavy (106%) | 4.86M | 2.44M | 652k | 1.79M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (68%) | Heavy (107%) | 4.85M | 2.31M | 685k | 1.63M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (60%) | Heavy (128%) | 4.09M | 1.38M | 758k | 619k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (51%) | Heavy (114%) | 3.89M | 2.35M | 646k | 1.70M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (59%) | Heavy (86%) | 2.30M | 1.39M | 588k | 800k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (91%) | Heavy (144%) | 5.82M | 3.45M | 788k | 2.67M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (105%) | Too heavy (170%) | 3.96M | 2.28M | 831k | 1.45M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (83%) | Heavy (147%) | 3.81M | 2.12M | 777k | 1.35M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (91%) | Too heavy (205%) | 3.31M | 1.89M | 931k | 958k | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (101%) | Too heavy (176%) | 3.25M | 2.13M | 866k | 1.26M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (84%) | Heavy (130%) | 3.13M | 1.93M | 689k | 1.24M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (85%) | Heavy (116%) | 3.11M | 2.12M | 709k | 1.41M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (88%) | Heavy (109%) | 2.37M | 1.43M | 639k | 791k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realistic:** the Falcon pieces (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, physical 7%) as gold allows; Depth Lorica or Gnome Armor (200: distance +3, energy 8%, physical 4%), Winged Boots, Foxtail Amulet. Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every distance point and protection on top is extra.

Best safe XP: Asura Mirror (5.10M). Best safe profit: Were Lions (2.40M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (24%) | Light (51%) | 5.10M | 2.13M | 499k | 1.63M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (48%) | Heavy (117%) | 6.31M | 3.12M | 695k | 2.43M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (50%) | Heavy (83%) | 5.59M | 3.46M | 604k | 2.85M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (46%) | Heavy (87%) | 5.33M | 3.24M | 592k | 2.65M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (61%) | Heavy (103%) | 5.07M | 2.42M | 683k | 1.73M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (51%) | Heavy (102%) | 5.07M | 2.54M | 650k | 1.89M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (54%) | Heavy (124%) | 4.31M | 1.45M | 759k | 694k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (46%) | Heavy (110%) | 4.06M | 2.45M | 645k | 1.81M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (74%) | Heavy (141%) | 3.98M | 2.22M | 775k | 1.44M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (75%) | Heavy (125%) | 3.30M | 2.03M | 689k | 1.34M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (76%) | Heavy (113%) | 3.28M | 2.24M | 711k | 1.53M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (79%) | Heavy (106%) | 2.50M | 1.51M | 640k | 866k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (53%) | Heavy (82%) | 2.41M | 1.45M | 587k | 867k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (82%) | Heavy (139%) | 6.09M | 3.61M | 785k | 2.82M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (94%) | Too heavy (164%) | 4.14M | 2.38M | 828k | 1.55M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (82%) | Too heavy (198%) | 3.49M | 1.99M | 928k | 1.06M | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (91%) | Too heavy (170%) | 3.41M | 2.23M | 864k | 1.37M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realistic:** the Falcon pieces (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, physical 7%) as gold allows; Depth Lorica or Gnome Armor (200: distance +3, energy 8%, physical 4%), Winged Boots, Foxtail Amulet. Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every distance point and protection on top is extra.

Best safe XP: Asura Mirror (5.14M). Best safe profit: Were Lions (2.49M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (22%) | Light (47%) | 5.14M | 2.14M | 496k | 1.65M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (44%) | Heavy (112%) | 6.52M | 3.23M | 694k | 2.53M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (74%) | Heavy (133%) | 6.32M | 3.75M | 782k | 2.96M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (45%) | Heavy (79%) | 5.72M | 3.54M | 600k | 2.94M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (41%) | Heavy (84%) | 5.57M | 3.39M | 591k | 2.80M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (46%) | Heavy (99%) | 5.31M | 2.67M | 650k | 2.02M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (55%) | Heavy (99%) | 5.28M | 2.51M | 681k | 1.83M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (49%) | Heavy (117%) | 4.37M | 1.47M | 749k | 723k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (41%) | Heavy (106%) | 4.23M | 2.56M | 644k | 1.91M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (67%) | Heavy (137%) | 4.15M | 2.31M | 774k | 1.54M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (74%) | Too heavy (192%) | 3.65M | 2.09M | 928k | 1.16M | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (68%) | Heavy (121%) | 3.44M | 2.12M | 690k | 1.43M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (69%) | Heavy (108%) | 3.40M | 2.32M | 707k | 1.61M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (71%) | Heavy (102%) | 2.62M | 1.58M | 641k | 937k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (47%) | Heavy (80%) | 2.51M | 1.52M | 588k | 929k | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (85%) | Too heavy (159%) | 4.34M | 2.50M | 830k | 1.67M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (82%) | Too heavy (163%) | 3.52M | 2.31M | 860k | 1.45M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Winter Court (6.77M). Best safe profit: Prison -3 (2.92M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (40%) | Heavy (108%) | 6.77M | 3.35M | 691k | 2.66M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (38%) | Heavy (81%) | 5.77M | 3.51M | 589k | 2.92M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (20%) | Light (46%) | 5.33M | 2.22M | 491k | 1.73M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (37%) | Heavy (103%) | 4.40M | 2.66M | 644k | 2.02M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (67%) | Heavy (128%) | 6.53M | 3.87M | 777k | 3.09M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (41%) | Heavy (76%) | 5.86M | 3.63M | 597k | 3.03M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | Heavy (96%) | 5.47M | 2.61M | 679k | 1.93M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (42%) | Heavy (94%) | 5.44M | 2.73M | 644k | 2.08M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (44%) | Heavy (115%) | 4.60M | 1.55M | 752k | 799k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (78%) | Too heavy (154%) | 4.51M | 2.60M | 829k | 1.77M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (61%) | Heavy (132%) | 4.28M | 2.39M | 771k | 1.62M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (67%) | Too heavy (186%) | 3.82M | 2.18M | 928k | 1.26M | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (75%) | Too heavy (157%) | 3.66M | 2.40M | 859k | 1.54M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (62%) | Heavy (116%) | 3.55M | 2.18M | 687k | 1.50M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (62%) | Heavy (105%) | 3.54M | 2.42M | 706k | 1.71M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (65%) | Heavy (99%) | 2.72M | 1.64M | 640k | 999k | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (43%) | Heavy (78%) | 2.64M | 1.59M | 590k | 1.00M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Winter Court (6.99M). Best safe profit: Were Hyenas (3.29M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | Heavy (104%) | 6.99M | 3.46M | 688k | 2.77M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (38%) | Heavy (76%) | 6.27M | 3.88M | 594k | 3.29M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (34%) | Heavy (78%) | 5.94M | 3.61M | 586k | 3.03M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (38%) | Heavy (91%) | 5.68M | 2.85M | 644k | 2.21M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (18%) | Light (44%) | 5.52M | 2.30M | 491k | 1.81M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (34%) | Heavy (100%) | 4.59M | 2.77M | 644k | 2.13M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (39%) | Light (75%) | 2.74M | 1.66M | 591k | 1.07M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (74%) | Too heavy (155%) | 7.68M | 3.07M | 850k | 2.22M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (62%) | Heavy (124%) | 6.77M | 4.02M | 776k | 3.24M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (46%) | Heavy (92%) | 5.68M | 2.70M | 677k | 2.03M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (71%) | Heavy (149%) | 4.70M | 2.71M | 829k | 1.88M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (56%) | Heavy (128%) | 4.48M | 2.50M | 772k | 1.73M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (62%) | Too heavy (180%) | 4.00M | 2.29M | 929k | 1.36M | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (69%) | Too heavy (152%) | 3.80M | 2.49M | 856k | 1.63M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (57%) | Heavy (102%) | 3.72M | 2.54M | 707k | 1.83M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (57%) | Heavy (113%) | 3.71M | 2.28M | 687k | 1.59M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (60%) | Heavy (96%) | 2.86M | 1.72M | 643k | 1.08M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Winter Court (7.21M). Best safe profit: Were Hyenas (3.35M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | Heavy (103%) | 7.21M | 3.57M | 686k | 2.88M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (35%) | Light (74%) | 6.36M | 3.93M | 588k | 3.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (32%) | Heavy (77%) | 6.11M | 3.72M | 585k | 3.13M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (35%) | Heavy (90%) | 5.85M | 2.93M | 644k | 2.29M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (16%) | Light (43%) | 5.62M | 2.34M | 489k | 1.85M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (32%) | Heavy (98%) | 4.72M | 2.85M | 642k | 2.21M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (37%) | Light (75%) | 2.85M | 1.72M | 591k | 1.13M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (69%) | Too heavy (153%) | 7.93M | 3.17M | 848k | 2.32M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (57%) | Heavy (121%) | 6.92M | 4.11M | 770k | 3.34M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (43%) | Heavy (91%) | 5.83M | 2.78M | 674k | 2.10M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (66%) | Heavy (147%) | 4.86M | 2.80M | 830k | 1.97M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (52%) | Heavy (126%) | 4.61M | 2.57M | 771k | 1.80M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (57%) | Too heavy (178%) | 4.14M | 2.36M | 928k | 1.43M | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (64%) | Heavy (150%) | 3.93M | 2.57M | 857k | 1.72M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (52%) | Heavy (112%) | 3.84M | 2.36M | 688k | 1.67M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (53%) | Heavy (100%) | 3.80M | 2.59M | 705k | 1.89M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (55%) | Heavy (95%) | 2.95M | 1.78M | 643k | 1.14M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Winter Court (7.37M). Best safe profit: Were Hyenas (3.35M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (31%) | Heavy (98%) | 7.37M | 3.65M | 680k | 2.97M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (32%) | Light (69%) | 6.36M | 3.93M | 580k | 3.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (29%) | Light (74%) | 6.30M | 3.83M | 583k | 3.25M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | Heavy (88%) | 6.03M | 2.87M | 674k | 2.20M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Safe (33%) | Heavy (86%) | 6.00M | 3.01M | 639k | 2.37M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (15%) | Light (41%) | 5.76M | 2.40M | 489k | 1.91M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (29%) | Heavy (95%) | 4.87M | 2.94M | 641k | 2.30M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Safe (34%) | Light (72%) | 2.94M | 1.77M | 590k | 1.18M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (64%) | Heavy (148%) | 8.20M | 3.28M | 847k | 2.43M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (53%) | Heavy (118%) | 7.17M | 4.26M | 770k | 3.48M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (62%) | Heavy (142%) | 5.01M | 2.88M | 827k | 2.06M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (48%) | Heavy (122%) | 4.77M | 2.66M | 769k | 1.89M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (53%) | Too heavy (171%) | 4.27M | 2.44M | 924k | 1.51M | 3.8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (59%) | Heavy (145%) | 4.04M | 2.65M | 853k | 1.79M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (49%) | Heavy (97%) | 3.95M | 2.70M | 704k | 1.99M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (49%) | Heavy (107%) | 3.91M | 2.41M | 681k | 1.73M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (51%) | Heavy (92%) | 3.07M | 1.85M | 643k | 1.21M | 2.3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (7.58M). Best safe profit: Prison -3 (3.39M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (29%) | Heavy (94%) | 7.58M | 3.75M | 679k | 3.07M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (27%) | Light (72%) | 6.53M | 3.97M | 582k | 3.39M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (30%) | Light (65%) | 6.40M | 3.96M | 575k | 3.38M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (60%) | Heavy (142%) | 8.37M | 3.34M | 837k | 2.51M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | Heavy (114%) | 7.41M | 4.39M | 768k | 3.63M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (105%) | Too heavy (275%) | 7.87M | 4.81M | 1.55M | 3.26M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (101%) | Too heavy (327%) | 6.60M | 3.85M | 1.85M | 2.00M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (207%) | Too heavy (571%) | 6.50M | 3.47M | 3.52M | -57k | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 20k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (175%) | Too heavy (388%) | 5.90M | 3.99M | 2.26M | 1.73M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (133%) | Too heavy (349%) | 5.73M | 3.64M | 2.05M | 1.58M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (161%) | Too heavy (437%) | 5.10M | 2.59M | 2.59M | -6k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit with pulls of up to 2: 110k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (191%) | Too heavy (485%) | 5.06M | 4.02M | 2.90M | 1.12M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (180%) | Too heavy (479%) | 5.02M | 3.17M | 2.89M | 274k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (120%) | Too heavy (225%) | 4.74M | 765k | 1.23M | -462k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -346k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (186%) | Too heavy (554%) | 4.08M | 2.24M | 3.39M | -1.14M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -418k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (7.86M). Best safe profit: Prison -3 (3.48M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (27%) | Heavy (92%) | 7.86M | 3.89M | 677k | 3.21M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (25%) | Light (69%) | 6.66M | 4.06M | 578k | 3.48M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (34%) | Heavy (83%) | 6.44M | 3.07M | 671k | 2.40M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (56%) | Heavy (138%) | 8.70M | 3.48M | 838k | 2.64M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (46%) | Heavy (109%) | 7.58M | 4.50M | 762k | 3.73M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (99%) | Too heavy (266%) | 8.09M | 4.94M | 1.52M | 3.43M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (95%) | Too heavy (317%) | 6.82M | 3.97M | 1.82M | 2.15M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (194%) | Too heavy (553%) | 6.71M | 3.58M | 3.48M | 96k | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; most profit with pulls of up to 2: 132k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (164%) | Too heavy (378%) | 6.12M | 4.14M | 2.24M | 1.90M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (125%) | Too heavy (338%) | 5.90M | 3.75M | 2.03M | 1.72M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (151%) | Too heavy (425%) | 5.29M | 2.68M | 2.57M | 111k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit with pulls of up to 2: 204k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (180%) | Too heavy (471%) | 5.23M | 4.16M | 2.87M | 1.28M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (169%) | Too heavy (467%) | 5.22M | 3.29M | 2.88M | 413k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (113%) | Too heavy (219%) | 4.88M | 788k | 1.20M | -415k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -335k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (174%) | Too heavy (538%) | 4.22M | 2.32M | 3.35M | -1.03M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -377k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (8.16M). Best safe profit: Prison -3 (3.55M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (25%) | Heavy (90%) | 8.16M | 4.04M | 680k | 3.36M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (24%) | Light (68%) | 6.78M | 4.12M | 582k | 3.54M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (32%) | Heavy (80%) | 6.59M | 3.14M | 667k | 2.47M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (52%) | Heavy (133%) | 8.84M | 3.53M | 831k | 2.70M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (44%) | Heavy (106%) | 7.76M | 4.61M | 759k | 3.85M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (93%) | Too heavy (258%) | 8.32M | 5.09M | 1.51M | 3.58M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (89%) | Too heavy (311%) | 7.10M | 4.14M | 1.83M | 2.31M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (183%) | Too heavy (540%) | 6.96M | 3.71M | 3.48M | 233k | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (155%) | Too heavy (367%) | 6.32M | 4.28M | 2.23M | 2.05M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (118%) | Too heavy (328%) | 6.07M | 3.86M | 2.01M | 1.84M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (143%) | Too heavy (411%) | 5.44M | 2.76M | 2.54M | 216k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit with pulls of up to 2: 288k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (170%) | Too heavy (459%) | 5.41M | 4.30M | 2.86M | 1.44M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (160%) | Too heavy (456%) | 5.41M | 3.41M | 2.87M | 541k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (106%) | Too heavy (213%) | 5.04M | 813k | 1.19M | -382k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -324k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (165%) | Too heavy (524%) | 4.37M | 2.41M | 3.34M | -934k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -340k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (8.36M). Best safe profit: Prison -3 (3.66M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (24%) | Heavy (89%) | 8.36M | 4.14M | 679k | 3.46M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (22%) | Light (65%) | 6.95M | 4.23M | 573k | 3.66M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (30%) | Heavy (79%) | 6.79M | 3.24M | 668k | 2.57M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (50%) | Heavy (130%) | 9.01M | 3.60M | 827k | 2.77M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (41%) | Heavy (105%) | 8.01M | 4.75M | 759k | 3.99M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (88%) | Too heavy (255%) | 8.58M | 5.24M | 1.50M | 3.74M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (84%) | Too heavy (307%) | 7.29M | 4.25M | 1.81M | 2.44M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (174%) | Too heavy (534%) | 7.17M | 3.82M | 3.46M | 357k | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (147%) | Too heavy (364%) | 6.52M | 4.41M | 2.22M | 2.19M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (112%) | Too heavy (324%) | 6.25M | 3.97M | 2.00M | 1.97M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (135%) | Too heavy (407%) | 5.62M | 2.85M | 2.54M | 313k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit with pulls of up to 2: 366k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (161%) | Too heavy (452%) | 5.56M | 4.42M | 2.84M | 1.58M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (151%) | Too heavy (449%) | 5.56M | 3.51M | 2.85M | 661k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (101%) | Too heavy (211%) | 5.19M | 837k | 1.19M | -351k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -314k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (156%) | Too heavy (520%) | 4.51M | 2.49M | 3.34M | -854k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -311k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica or Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, with Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (8.48M). Best safe profit: True Asura (4.10M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (22%) | Heavy (85%) | 8.48M | 4.20M | 673k | 3.53M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Safe (39%) | Heavy (101%) | 8.19M | 4.86M | 754k | 4.10M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (21%) | Light (63%) | 7.20M | 4.38M | 572k | 3.81M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (29%) | Heavy (76%) | 6.96M | 3.32M | 665k | 2.65M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (47%) | Heavy (125%) | 9.20M | 3.68M | 819k | 2.86M | 6.2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Hard (80%) | Too heavy (299%) | 7.52M | 4.38M | 1.79M | 2.59M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (84%) | Too heavy (247%) | 8.78M | 5.37M | 1.46M | 3.90M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (165%) | Too heavy (517%) | 7.37M | 3.93M | 3.42M | 506k | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (139%) | Too heavy (353%) | 6.73M | 4.55M | 2.20M | 2.35M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (106%) | Too heavy (315%) | 6.44M | 4.09M | 1.98M | 2.11M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (128%) | Too heavy (396%) | 5.81M | 2.94M | 2.51M | 430k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit with pulls of up to 2: 459k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (143%) | Too heavy (438%) | 5.75M | 3.63M | 2.83M | 801k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (152%) | Too heavy (440%) | 5.73M | 4.56M | 2.82M | 1.74M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (95%) | Too heavy (204%) | 5.30M | 855k | 1.16M | -303k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (148%) | Too heavy (504%) | 4.65M | 2.56M | 3.30M | -744k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -270k/h |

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
