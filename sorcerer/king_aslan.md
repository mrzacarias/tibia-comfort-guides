# King Aslan instanced hunts: sorcerer (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo sorcerer makes in each one, 50 levels at a time, with the same model as the [public guides](../game_mechanics.md#how-the-numbers-are-made), adapted to a sorcerer and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical sorcerer handles safely: 50: none safe; 100: 937k (Ancient Scarab); 150: 1.02M (Ancient Scarab); 200: 2.02M (Hero Fortress); 250: 2.44M (Hero Fortress); 300: 3.07M (Hero Fortress); 400: 3.15M (Hero Fortress); 500: 3.38M (Hero Fortress); 600: 4.93M (Asura Mirror); 800: 5.41M (Asura Mirror); 1000: 7.37M (Were Hyenas).
- **Danger:** a sorcerer has about a third of a knight's health, but `exura vita` heals most of it every second, and Danger counts that. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested sorcerer hunted the Hero instance at levels 214 to 225, where it shows as Safe (about 25%). 15.25's Mana Buffer (a hit that would kill you drains mana instead, 10 mana per point of damage) is a last save; the numbers don't count it.
- **Positioning:** the numbers assume at most 4 monsters next to you (a half box against a wall holds 5, a corner box 3). Kiting (walking with the pull behind you) takes less damage than any box: use it where an instance shows as Hard.
- **The macro the numbers use** (King Aslan's macro helper):
  - Two or more monsters: Death Echo (`exevo mort ora`, from level 120) > Avalanche rune. Below 120, Avalanche alone.
  - Eight or more: Hell's Core (`exevo gran mas flam`) first. The numbers give it to the 8-monster pulls only.
  - One monster: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. A Hell's Core cast right after Death Echo does death damage.
  - Healing: `exura` at 90% health, `exura gran` at 70%, `exura vita` at 40%, strong health potion at 50%, great mana potion at 70% mana. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**. Avalanche runes count as supplies (64 gold each).
- **Staff and wand shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a sorcerer's supplies stay far below a knight's in the same instance.
- **Magic Shield (`utamo vita`) is not in the macro or the numbers.**
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the guide splits each kill into fighting and walking + looting. On eight tested hunts (levels 216 to 350: seven in the Hero instance, one in Were Lions), the real fights were 1.7 times faster than the model's near level 220 and 2.75 times faster from 300 (a straight line between, flat outside: gear, Wheel and macros add damage the model doesn't track), and walking + looting took only 0.4 seconds a kill (area looting, a dense private instance; the model counts about 2.7). So instances with long fights (monsters with a lot of health) get a smaller boost than Hero's short ones. Were Lions at 350 lands at 1.01 times the real hunt (one factor on the whole kill read it 28% high). Kills, XP, loot and supplies per hour follow, as far as the respawn allows; the eight hunts land within 5% of the guide. The model's fights also last longer per kill than the real ones, so it spent more supplies per kill than the hunts (116 gold against 48 at 216, 94 against 53 at 302): supplies are cut to 49%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## The numbers in this guide
How the model works: [Game mechanics](../game_mechanics.md#how-the-numbers-are-made). What this guide adds:

- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical sorcerer: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 (energy, 18 mana a shot) and no imbuements (as the tested hunt). A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP. Spell damage uses Canary's formulas (King Aslan runs on Canary); Death Echo, too new for Canary, uses its TibiaWiki base power the same way. No Wheel spell augments. Area spells hit the whole pull.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) with 10 monsters (or as many as the spawns let you gather) on you (4 in melee, the rest from range, in the instance's usual mix): each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura vita`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- **Steady** is the damage you take an hour against your strongest heal spell cast every second (100%: it heals non-stop just to keep up; above that, potions cover the rest). **Light** is up to 75%, **Heavy** up to 150%, **Too heavy** above: even the spell and a potion every second barely keep up.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical sorcerer has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level 214 to about 218, magic level 83, 9.6 minutes, December 2026: 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1,643 an hour, **1.83M raw XP an hour** (the kills times TibiaWiki's experience, within 54 points), 82k supplies and 260k healing an hour; the loot was worth 98k at NPC prices (about 610k an hour; the Hunt Analyser said 819k with its own prices). That's 1.6 times the Global drop rates' value: rare crown items swing a 10-minute sample, so the guide keeps King Aslan's 2×. The model before calibration, at 216 (mid-hunt) with magic level 83: 640 kills, 698k raw XP an hour, 116 gold of supplies a kill (the hunt: 50). Played in half boxes against a wall, no imbuements, no Magic Shield.
- **Hero Fortress again**, the same sorcerer right after, level ~218 to ~225, 11.8 minutes: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,762 an hour, **1.96M raw XP an hour** (exactly the kills times TibiaWiki's experience), 81k supplies and 298k healing an hour; the loot was worth 161k at NPC prices (about 820k an hour), 2.0 times the Global drop rates' value. The model before calibration, at 221: 643 kills, 115 gold of supplies a kill (the hunt: 46). The two hunts set the level-220 point of the pace and the supplies cut.
- **Hero Fortress at level 302** (magic level 91), December 9, 10.2 minutes, with the tested sorcerer's own macro (Death Echo on 1+, Hell's Core on 4+, Avalanche on 2+): 443 kills (Hero 183, Vicious Squire 164, Renegade Knight 59, Vile Grandmaster 35, Lich 2) = 2,610 an hour, **2.90M raw XP an hour**, 140k supplies (53 a kill) and 334k healing an hour; loot about 1.2M an hour at NPC prices. With Great Fire Wave (`exevo gran flam hur`) on 2+ after Death Echo, 10 minutes: 2,460 kills and 2.76M raw XP an hour, 58 supplies a kill, so it stays out. The model before calibration, at 302: 685 kills an hour and 94 gold of supplies a kill. This hunt sets the level-300 point.
- For comparison, a level 235 knight in the same instance made 1,526 kills and 1.70M raw XP an hour, with 234k supplies (the knight guide).

## Levels 50–100

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Wand of Everblazing (65, fire) or Wand of Defiance (65, energy), then Dream Blossom Staff (80: energy, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) or Spellbook of Dark Mysteries (80: +3); an elemental robe (50: +8% against one element, −8% against another) or Calopteryx Cape (80: magic level +1, ice 5%); Batwing Hat (50: magic level +1), then Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Wand of Voodoo, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, elemental boots.
- **Impact:** Spellbook of Warding to Spellbook of Dark Mysteries is magic level +2, about +3.2% spell damage at level 80 (magic level 58).

No instance is safe for the typical sorcerer at 50; the least dangerous: Cyclop Edron (44% of your health in the worst round).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (67%) | Light (19%) | 648k | 332k | 70k | 261k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (55%) | Light (11%) | 519k | 373k | 47k | 326k | 3.5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Hard (44%) | Light (11%) | 358k | 109k | 44k | 65k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (826%) | Too heavy (174%) | 1.36M | 844k | 496k | 348k | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (105%) | Light (44%) | 720k | 380k | 137k | 243k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (153%) | Light (39%) | 576k | 0 | 146k | -146k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -44k/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (653%) | Heavy (136%) | 469k | 248k | 406k | -158k | 2.2 | Gazer Spectre 100%; most profit one group at a time: -20k/h |

## Levels 100–150

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Wand of Everblazing (65, fire) or Wand of Defiance (65, energy), then Dream Blossom Staff (80: energy, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) or Spellbook of Dark Mysteries (80: +3); an elemental robe (50: +8% against one element, −8% against another) or Calopteryx Cape (80: magic level +1, ice 5%); Batwing Hat (50: magic level +1), then Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Wand of Voodoo, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, elemental boots.
- **Impact:** Spellbook of Warding to Spellbook of Dark Mysteries is magic level +2, about +3.2% spell damage at level 80 (magic level 58).

Best safe XP: Ancient Scarab (937k). Best safe profit: Stonerefiner (472k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (37%) | Light (10%) | 937k | 480k | 54k | 425k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (29%) | Light (5%) | 685k | 492k | 20k | 472k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (23%) | Light (5%) | 468k | 143k | 31k | 112k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (58%) | Light (23%) | 1.20M | 632k | 115k | 517k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (78%) | Light (23%) | 866k | 0 | 108k | -108k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -2k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (439%) | Heavy (99%) | 2.13M | 1.32M | 299k | 1.02M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (339%) | Heavy (83%) | 1.05M | 552k | 238k | 314k | 2.2 | Gazer Spectre 100% |

## Levels 150–200

**Gear**

- **Realistic:** Dream Blossom Staff, then Energized Limb (180: fire, magic level +1, 2 slots) or Deepling Ceremonial Dagger (180: ice, +1); Arcane Ratbook (150: magic level +3, and Death Echo +5% critical extra damage) or Spirit Guide (180: +4, energy 6%); Royal Scale Robe (100: +2, fire 5%), Furious Frock (130: +2) or Dream Shroud (180: +3, energy 10%); keep the Yalahari Mask (+2, 1 slot for Void; Gill Gugel also gives +2 but has no imbuement slot); Gill Legs (150: +1) or Soulful Legs (180: +1, holy 8%); Pair of Nightmare Boots (140: +1, energy 6%) or Makeshift Boots (150: +1, fire 6%); Foxtail Amulet (100: physical 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), The Curse Spreads mission), Butterfly Ring.
- **Cheap:** keep your 50–120 gear: Dream Blossom Staff, Spellbook of Dark Mysteries, Calopteryx Cape, Yalahari Mask, Oriental Shoes, Butterfly Ring.
- **Impact:** every magic level from gear is about +1.1% spell damage at level 150 (magic level 85); a full set of +2 and +3 pieces adds about +10.5%.

Best safe XP: Ancient Scarab (1.02M). Best safe profit: Stonerefiner (613k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (26%) | Light (7%) | 1.02M | 523k | 54k | 469k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (40%) | Light (20%) | 929k | 453k | 117k | 336k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 362k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (20%) | Light (3%) | 887k | 637k | 24k | 613k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (16%) | Light (3%) | 592k | 181k | 22k | 158k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (42%) | Light (16%) | 1.78M | 938k | 98k | 839k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (55%) | Light (18%) | 946k | 0 | 86k | -86k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (435%) | Heavy (124%) | 1.82M | 549k | 571k | -21k | 4.1 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; most profit one group at a time: -1k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (355%) | Light (69%) | 1.69M | 914k | 235k | 678k | 3.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (194%) | Light (46%) | 1.60M | 1.22M | 191k | 1.03M | 4.0 | Werelion 44%, Werelioness 42%, White Lion 14%; most profit with pulls of up to 6: 1.05M/h |

## Levels 200–250

**Gear**

- **Realistic:** Wand of Destruction (200: energy, 2 slots), Lion Wand (220: ice, magic level +2), then Eldritch Wand (250: fire, +2, fire magic level +1) or Naga Wand (250: energy, +2, energy magic level +1); an elemental raiment (200: +4, +8% against one element, −8% against another), Toga Mortis (220: +4, death 6%) or Dawnfire Sherwani (270: +4, fire 10%); Gnome Helmet (200: +2, 2 slots) or Galea Mortis (220: +2, death 6%, 2 slots); Gnome Legs (200: +2, energy 7%) or Stoic Iks Faulds (250: +2, fire 6%); Alchemist's Boots (250: +1, physical 2%); Lion Spellbook (220: +4, physical 3%, ice 7%).
- **Cheap:** Energized Limb, Arcane Ratbook, Dream Shroud, Yalahari Mask, Gill Legs, Pair of Nightmare Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** a +4 armor over a +2 one is about +1.7% spell damage at level 250 (magic level 98).

Best safe XP: Hero Fortress (2.02M). Best safe profit: Hero Fortress (977k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (32%) | Light (14%) | 2.02M | 1.07M | 90k | 977k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (19%) | Light (6%) | 1.15M | 588k | 47k | 540k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (28%) | Light (16%) | 986k | 481k | 105k | 376k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (14%) | Light (3%) | 960k | 690k | 36k | 654k | 3.5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (12%) | Light (2%) | 637k | 194k | 17k | 177k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (43%) | Light (16%) | 806k | 0 | 61k | -61k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (340%) | Heavy (111%) | 2.11M | 635k | 505k | 130k | 4.1 | Burster Spectre 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (259%) | Light (60%) | 1.94M | 1.05M | 215k | 833k | 3.5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (140%) | Light (40%) | 1.82M | 1.38M | 177k | 1.21M | 4.0 | Werelion 44%, Werelioness 42%, White Lion 14%; most profit with pulls of up to 6: 1.23M/h |

## Levels 250–300

**Gear**

- **Realistic:** Wand of Destruction (200: energy, 2 slots), Lion Wand (220: ice, magic level +2), then Eldritch Wand (250: fire, +2, fire magic level +1) or Naga Wand (250: energy, +2, energy magic level +1); an elemental raiment (200: +4, +8% against one element, −8% against another), Toga Mortis (220: +4, death 6%) or Dawnfire Sherwani (270: +4, fire 10%); Gnome Helmet (200: +2, 2 slots) or Galea Mortis (220: +2, death 6%, 2 slots); Gnome Legs (200: +2, energy 7%) or Stoic Iks Faulds (250: +2, fire 6%); Alchemist's Boots (250: +1, physical 2%); Lion Spellbook (220: +4, physical 3%, ice 7%).
- **Cheap:** Energized Limb, Arcane Ratbook, Dream Shroud, Yalahari Mask, Gill Legs, Pair of Nightmare Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** a +4 armor over a +2 one is about +1.7% spell damage at level 250 (magic level 98).

Best safe XP: Hero Fortress (2.44M). Best safe profit: Hero Fortress (1.19M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (26%) | Light (15%) | 2.44M | 1.29M | 102k | 1.19M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (15%) | Light (6%) | 1.32M | 675k | 51k | 623k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (23%) | Light (19%) | 1.28M | 622k | 87k | 535k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | Light (3%) | 1.17M | 839k | 29k | 810k | 3.5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (10%) | Light (2%) | 741k | 226k | 14k | 212k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (46%) | Light (18%) | 2.17M | 1.69M | 127k | 1.57M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 1.59M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (372%) | Heavy (144%) | 4.61M | 1.84M | 723k | 1.12M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (178%) | Heavy (99%) | 3.88M | 1.92M | 327k | 1.59M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (184%) | Heavy (86%) | 3.50M | 1.18M | 304k | 877k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (175%) | Light (74%) | 3.20M | 1.95M | 254k | 1.69M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (184%) | Light (71%) | 3.13M | 1.56M | 261k | 1.29M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (83%) | Light (45%) | 3.03M | 1.26M | 197k | 1.07M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (168%) | Heavy (82%) | 2.51M | 1.20M | 308k | 895k | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (222%) | Heavy (92%) | 2.22M | 995k | 347k | 648k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (89%) | Light (51%) | 1.98M | 1.28M | 233k | 1.05M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (352%) | Heavy (134%) | 1.94M | 983k | 580k | 402k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better; most profit one group at a time: 449k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (153%) | Light (59%) | 1.53M | 703k | 184k | 519k | 2.9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (92%) | Light (36%) | 1.24M | 789k | 118k | 670k | 1.7 | Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (88%) | Light (57%) | 517k | 309k | 188k | 121k | 3.1 | Spectre 23%, Undead Dragon 22%, Nightmare 19%; takes only 40% of death and ice damage: fire or energy spells fit better |

## Levels 300–350

**Gear**

- **Realistic:** Falcon Wand (300: energy, magic level +3, fire 8%) or Inferniarch Wand (300: +3, fire magic level +1); Eldritch Folio (300: +4, death magic level +1: a stronger natural Death Echo) or Stag Spellbook (350: +5); Arcane Dragon Robe (300: +3, energy magic level +1, ice 12%); Falcon Circlet (300: +2, fire 9%, 2 slots) or Stag Helmet (350: +2, fire magic level +2); Dawnfire Pantaloons (300: +2, physical 3%); Norcferatu Fangstompers (270: +1, death 3%).
- **Cheap:** Eldritch Wand or Naga Wand, Lion Spellbook, Toga Mortis, Gnome Helmet, Gnome Legs, Alchemist's Boots.
- **Impact:** Lion Spellbook to Stag Spellbook is magic level +1, about +0.8% at level 350; Powerful Epiphany (+4) gives about +3.2%, so spend on imbuements first.

Best safe XP: Hero Fortress (3.07M). Best safe profit: Iksupan (2.01M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (22%) | Light (17%) | 3.07M | 1.62M | 123k | 1.50M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | Light (22%) | 2.78M | 2.16M | 154k | 2.01M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (13%) | Light (7%) | 1.56M | 799k | 58k | 741k | 4.0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19%; most profit with pulls of up to 6: 767k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (19%) | Light (20%) | 1.52M | 741k | 98k | 643k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | Light (3%) | 1.35M | 967k | 15k | 952k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (8%) | Light (3%) | 860k | 262k | 13k | 249k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (69%) | Light (54%) | 3.98M | 1.66M | 243k | 1.41M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (73%) | Light (64%) | 2.69M | 1.75M | 295k | 1.45M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (76%) | Light (45%) | 1.67M | 1.07M | 153k | 915k | 1.7 | Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (73%) | Light (73%) | 726k | 434k | 242k | 192k | 3.1 | Spectre 23%, Undead Dragon 22%, Nightmare 19%; takes only 40% of death and ice damage: fire or energy spells fit better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (313%) | Too heavy (175%) | 6.05M | 2.41M | 868k | 1.55M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (148%) | Heavy (123%) | 5.17M | 2.56M | 408k | 2.15M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (154%) | Heavy (107%) | 4.70M | 1.59M | 384k | 1.20M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (146%) | Heavy (92%) | 4.30M | 2.62M | 318k | 2.30M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (154%) | Heavy (88%) | 4.19M | 2.08M | 325k | 1.76M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (141%) | Heavy (103%) | 3.37M | 1.62M | 386k | 1.23M | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (186%) | Heavy (117%) | 3.01M | 1.35M | 413k | 935k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (295%) | Too heavy (168%) | 2.61M | 1.32M | 701k | 620k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better; most profit with pulls of up to 2: 651k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (127%) | Light (75%) | 2.08M | 957k | 233k | 724k | 2.9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

**Gear**

- **Realistic:** Falcon Wand (300: energy, magic level +3, fire 8%) or Inferniarch Wand (300: +3, fire magic level +1); Eldritch Folio (300: +4, death magic level +1: a stronger natural Death Echo) or Stag Spellbook (350: +5); Arcane Dragon Robe (300: +3, energy magic level +1, ice 12%); Falcon Circlet (300: +2, fire 9%, 2 slots) or Stag Helmet (350: +2, fire magic level +2); Dawnfire Pantaloons (300: +2, physical 3%); Norcferatu Fangstompers (270: +1, death 3%).
- **Cheap:** Eldritch Wand or Naga Wand, Lion Spellbook, Toga Mortis, Gnome Helmet, Gnome Legs, Alchemist's Boots.
- **Impact:** Lion Spellbook to Stag Spellbook is magic level +1, about +0.8% at level 350; Powerful Epiphany (+4) gives about +3.2%, so spend on imbuements first.

Best safe XP: Hero Fortress (3.09M). Best safe profit: Iksupan (2.03M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | Light (16%) | 3.09M | 1.63M | 122k | 1.51M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | Light (20%) | 2.77M | 2.15M | 152k | 2.00M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; most profit with pulls of up to 6: 2.03M/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (11%) | Light (7%) | 1.54M | 791k | 32k | 759k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (17%) | Light (19%) | 1.54M | 750k | 138k | 612k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; most profit with pulls of up to 2: 647k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | Light (3%) | 1.36M | 977k | 20k | 957k | 3.3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (58%) | Light (54%) | 4.23M | 1.76M | 241k | 1.52M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (78%) | Light (55%) | 3.17M | 2.41M | 248k | 2.16M | 4.0 | Werelion 44%, Werelioness 42%, White Lion 14%; most profit with pulls of up to 6: 2.21M/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (62%) | Light (62%) | 2.79M | 1.81M | 291k | 1.52M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (65%) | Light (45%) | 1.78M | 1.14M | 153k | 986k | 1.7 | Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (62%) | Light (71%) | 768k | 459k | 236k | 223k | 3.1 | Spectre 23%, Undead Dragon 22%, Nightmare 19%; takes only 40% of death and ice damage: fire or energy spells fit better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (269%) | Too heavy (172%) | 6.36M | 2.54M | 859k | 1.68M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (127%) | Heavy (119%) | 5.35M | 2.65M | 397k | 2.25M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (131%) | Heavy (104%) | 4.87M | 1.64M | 375k | 1.27M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (125%) | Heavy (89%) | 4.47M | 2.72M | 310k | 2.41M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (132%) | Heavy (84%) | 4.27M | 2.12M | 315k | 1.81M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (120%) | Heavy (99%) | 3.47M | 1.66M | 377k | 1.29M | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (160%) | Heavy (113%) | 3.11M | 1.40M | 388k | 1.01M | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit with pulls of up to 6: 1.03M/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (254%) | Too heavy (163%) | 2.73M | 1.38M | 677k | 703k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes only 50% of death and ice damage: fire or energy spells fit better; most profit with pulls of up to 2: 726k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (109%) | Light (72%) | 2.15M | 988k | 226k | 762k | 2.9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 400–450

**Gear**

- **Realistic:** Soultainter (400: death, magic level +4, death 12%) or Crypt Bile (450: +4); Arcanomancer Folio (400: +5, fire and energy magic level +1); Soulmantle (400: +4, physical 4%, 2 slots); Arcanomancer Regalia (400: +3, physical 3%, earth 7%); Soulshanks (400: +3, death 10%); Sanguine Boots (500: +2, death magic level +1, physical 2%, ice 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Hero Fortress (3.15M). Best safe profit: Iksupan (2.11M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (17%) | Light (15%) | 3.15M | 1.66M | 117k | 1.54M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (50%) | Light (51%) | 4.27M | 1.78M | 233k | 1.54M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (80%) | Heavy (77%) | 3.44M | 1.82M | 317k | 1.50M | 2.2 | Gazer Spectre 100% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (68%) | Light (52%) | 3.24M | 2.46M | 192k | 2.27M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (53%) | Light (60%) | 2.91M | 1.89M | 285k | 1.61M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (124%) | Heavy (95%) | 5.47M | 2.75M | 321k | 2.43M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (133%) | Heavy (88%) | 5.42M | 2.58M | 331k | 2.25M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (186%) | Heavy (126%) | 4.23M | 2.51M | 482k | 2.03M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (231%) | Heavy (150%) | 4.19M | 2.41M | 633k | 1.78M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (172%) | Heavy (127%) | 3.83M | 2.14M | 448k | 1.69M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (210%) | Heavy (147%) | 3.52M | 2.31M | 602k | 1.71M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (217%) | Too heavy (191%) | 3.28M | 1.87M | 964k | 910k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (178%) | Heavy (116%) | 3.20M | 1.97M | 345k | 1.62M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (107%) | Heavy (108%) | 3.16M | 1.91M | 350k | 1.56M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (177%) | Heavy (110%) | 3.01M | 2.05M | 406k | 1.65M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 1.67M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (125%) | Light (67%) | 2.41M | 1.46M | 224k | 1.23M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (176%) | Light (73%) | 834k | 502k | 178k | 325k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realistic:** Soultainter (400: death, magic level +4, death 12%) or Crypt Bile (450: +4); Arcanomancer Folio (400: +5, fire and energy magic level +1); Soulmantle (400: +4, physical 4%, 2 slots); Arcanomancer Regalia (400: +3, physical 3%, earth 7%); Soulshanks (400: +3, death 10%); Sanguine Boots (500: +2, death magic level +1, physical 2%, ice 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Hero Fortress (3.29M). Best safe profit: Iksupan (2.30M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (15%) | Light (15%) | 3.29M | 1.74M | 116k | 1.62M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (26%) | Light (20%) | 3.13M | 2.44M | 143k | 2.30M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (45%) | Light (50%) | 4.49M | 1.87M | 231k | 1.64M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (70%) | Light (72%) | 3.44M | 1.82M | 305k | 1.51M | 2.2 | Gazer Spectre 100% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (60%) | Light (50%) | 3.36M | 2.55M | 186k | 2.37M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (110%) | Heavy (93%) | 5.71M | 2.86M | 315k | 2.55M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (117%) | Heavy (85%) | 5.58M | 2.66M | 324k | 2.33M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (165%) | Heavy (122%) | 4.36M | 2.59M | 440k | 2.15M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (205%) | Heavy (145%) | 4.34M | 2.50M | 598k | 1.90M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (153%) | Heavy (123%) | 3.97M | 2.21M | 410k | 1.80M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (186%) | Heavy (142%) | 3.64M | 2.38M | 559k | 1.82M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (193%) | Too heavy (186%) | 3.42M | 1.96M | 930k | 1.03M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (158%) | Heavy (112%) | 3.30M | 2.03M | 335k | 1.69M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (94%) | Heavy (105%) | 3.28M | 1.98M | 342k | 1.64M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (157%) | Heavy (107%) | 3.12M | 2.13M | 397k | 1.73M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 1.76M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (111%) | Light (66%) | 2.52M | 1.52M | 220k | 1.30M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (157%) | Light (71%) | 841k | 507k | 171k | 336k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realistic:** Soultainter (400: death, magic level +4, death 12%) or Crypt Bile (450: +4); Arcanomancer Folio (400: +5, fire and energy magic level +1); Soulmantle (400: +4, physical 4%, 2 slots); Arcanomancer Regalia (400: +3, physical 3%, earth 7%); Soulshanks (400: +3, death 10%); Sanguine Boots (500: +2, death magic level +1, physical 2%, ice 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Hero Fortress (3.38M). Best safe profit: Iksupan (2.38M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | Light (14%) | 3.38M | 1.78M | 112k | 1.67M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (24%) | Light (19%) | 3.24M | 2.52M | 139k | 2.38M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (41%) | Light (48%) | 4.64M | 1.93M | 225k | 1.71M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (62%) | Light (72%) | 3.68M | 1.95M | 305k | 1.64M | 2.2 | Gazer Spectre 100% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (53%) | Light (48%) | 3.45M | 2.62M | 228k | 2.39M | 4.0 | Werelion 44%, Werelioness 42%, White Lion 14%; most profit with pulls of up to 6: 2.44M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (98%) | Heavy (90%) | 5.86M | 2.94M | 307k | 2.63M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (105%) | Heavy (83%) | 5.80M | 2.76M | 318k | 2.45M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (148%) | Heavy (118%) | 4.49M | 2.66M | 398k | 2.27M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (184%) | Heavy (141%) | 4.49M | 2.58M | 563k | 2.02M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (137%) | Heavy (120%) | 4.10M | 2.29M | 392k | 1.90M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (167%) | Heavy (139%) | 3.78M | 2.47M | 521k | 1.95M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (173%) | Too heavy (180%) | 3.55M | 2.03M | 890k | 1.14M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (142%) | Heavy (110%) | 3.43M | 2.11M | 328k | 1.78M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (84%) | Heavy (102%) | 3.39M | 2.05M | 334k | 1.72M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (141%) | Heavy (104%) | 3.23M | 2.20M | 389k | 1.82M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 1.84M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (99%) | Light (64%) | 2.61M | 1.58M | 217k | 1.36M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (140%) | Light (69%) | 848k | 511k | 165k | 346k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realistic:** Soultainter (400: death, magic level +4, death 12%) or Crypt Bile (450: +4); Arcanomancer Folio (400: +5, fire and energy magic level +1); Soulmantle (400: +4, physical 4%, 2 slots); Arcanomancer Regalia (400: +3, physical 3%, earth 7%); Soulshanks (400: +3, death 10%); Sanguine Boots (500: +2, death magic level +1, physical 2%, ice 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Asura Mirror (4.69M). Best safe profit: Iksupan (2.39M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | Light (46%) | 4.69M | 1.95M | 218k | 1.74M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (73%) | Light (68%) | 6.31M | 3.90M | 250k | 3.65M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (79%) | Heavy (106%) | 6.09M | 3.02M | 361k | 2.66M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (77%) | Heavy (78%) | 5.14M | 3.13M | 282k | 2.85M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Hard (74%) | Heavy (89%) | 4.03M | 1.93M | 347k | 1.58M | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (76%) | Heavy (99%) | 3.52M | 2.12M | 327k | 1.80M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (89%) | Heavy (88%) | 6.07M | 3.05M | 301k | 2.75M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (95%) | Heavy (81%) | 5.97M | 2.85M | 311k | 2.54M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (134%) | Heavy (114%) | 4.64M | 2.75M | 380k | 2.37M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (167%) | Heavy (138%) | 4.64M | 2.67M | 528k | 2.15M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (124%) | Heavy (116%) | 4.23M | 2.36M | 383k | 1.98M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (152%) | Heavy (135%) | 3.90M | 2.55M | 480k | 2.07M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (157%) | Too heavy (175%) | 3.68M | 2.10M | 850k | 1.25M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (128%) | Heavy (106%) | 3.54M | 2.18M | 321k | 1.86M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (128%) | Heavy (101%) | 3.33M | 2.27M | 380k | 1.89M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 1.92M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (89%) | Light (62%) | 2.73M | 1.65M | 215k | 1.43M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (127%) | Light (67%) | 855k | 516k | 159k | 356k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Sanguine Coil (600: fire, magic level +4, fire and energy magic level +1) with Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (4.93M). Best safe profit: Iksupan (2.43M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (66%) | Light (69%) | 6.63M | 4.10M | 246k | 3.86M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (72%) | Heavy (102%) | 6.17M | 3.05M | 353k | 2.70M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (74%) | Heavy (91%) | 5.74M | 1.94M | 339k | 1.60M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (71%) | Heavy (77%) | 5.30M | 3.23M | 278k | 2.95M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (75%) | Light (74%) | 5.06M | 2.51M | 283k | 2.23M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (69%) | Heavy (97%) | 3.62M | 2.19M | 322k | 1.86M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (81%) | Heavy (86%) | 6.22M | 3.12M | 296k | 2.83M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (87%) | Heavy (79%) | 6.10M | 2.91M | 306k | 2.60M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (123%) | Heavy (112%) | 4.77M | 2.83M | 373k | 2.46M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (153%) | Heavy (135%) | 4.77M | 2.75M | 501k | 2.24M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (113%) | Heavy (115%) | 4.35M | 2.43M | 377k | 2.05M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (139%) | Heavy (133%) | 4.00M | 2.62M | 450k | 2.17M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (144%) | Too heavy (173%) | 3.81M | 2.18M | 828k | 1.35M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (117%) | Heavy (105%) | 3.68M | 2.27M | 318k | 1.95M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (117%) | Heavy (99%) | 3.41M | 2.33M | 374k | 1.96M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 1.98M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (82%) | Light (61%) | 2.82M | 1.70M | 212k | 1.49M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (116%) | Light (65%) | 860k | 518k | 155k | 363k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Sanguine Coil (600: fire, magic level +4, fire and energy magic level +1) with Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.03M). Best safe profit: Were Lions (2.74M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (61%) | Light (66%) | 6.63M | 4.10M | 239k | 3.86M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (66%) | Heavy (101%) | 6.37M | 3.15M | 349k | 2.81M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (74%) | Heavy (84%) | 6.35M | 3.19M | 290k | 2.90M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (80%) | Heavy (78%) | 6.26M | 2.98M | 302k | 2.68M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (68%) | Heavy (89%) | 5.84M | 1.97M | 333k | 1.64M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (65%) | Heavy (76%) | 5.45M | 3.32M | 274k | 3.05M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (69%) | Light (71%) | 5.10M | 2.53M | 276k | 2.25M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (63%) | Heavy (96%) | 3.73M | 2.25M | 319k | 1.94M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (75%) | Light (60%) | 2.89M | 1.75M | 209k | 1.54M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (141%) | Heavy (133%) | 4.90M | 2.82M | 478k | 2.35M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (113%) | Heavy (110%) | 4.89M | 2.90M | 366k | 2.53M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (104%) | Heavy (113%) | 4.47M | 2.49M | 372k | 2.12M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (128%) | Heavy (130%) | 4.09M | 2.68M | 417k | 2.26M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (133%) | Too heavy (169%) | 3.91M | 2.23M | 795k | 1.44M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (108%) | Heavy (104%) | 3.78M | 2.33M | 313k | 2.01M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (108%) | Heavy (97%) | 3.50M | 2.39M | 369k | 2.02M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 2.05M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (107%) | Light (64%) | 865k | 521k | 151k | 370k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Sanguine Coil (600: fire, magic level +4, fire and energy magic level +1) with Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.07M). Best safe profit: Were Lions (2.76M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | Light (62%) | 6.63M | 4.10M | 232k | 3.87M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (68%) | Heavy (82%) | 6.56M | 3.29M | 286k | 3.01M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (61%) | Heavy (98%) | 6.49M | 3.21M | 341k | 2.87M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (73%) | Heavy (76%) | 6.46M | 3.08M | 297k | 2.78M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (63%) | Heavy (88%) | 6.09M | 2.05M | 329k | 1.73M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (60%) | Light (73%) | 5.59M | 3.40M | 268k | 3.14M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (63%) | Light (70%) | 5.28M | 2.62M | 274k | 2.35M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (58%) | Heavy (94%) | 3.85M | 2.32M | 313k | 2.01M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (69%) | Light (59%) | 3.02M | 1.82M | 207k | 1.62M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (131%) | Heavy (130%) | 5.07M | 2.92M | 445k | 2.47M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (105%) | Heavy (107%) | 5.00M | 2.97M | 357k | 2.61M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (96%) | Heavy (109%) | 4.59M | 2.56M | 363k | 2.19M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (118%) | Heavy (126%) | 4.21M | 2.76M | 402k | 2.36M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (123%) | Too heavy (165%) | 4.05M | 2.31M | 761k | 1.55M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (100%) | Heavy (100%) | 3.87M | 2.38M | 305k | 2.08M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (100%) | Heavy (94%) | 3.61M | 2.46M | 362k | 2.10M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 2.13M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (99%) | Light (62%) | 872k | 525k | 146k | 379k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Sanguine Coil (600: fire, magic level +4, fire and energy magic level +1) with Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.28M). Best safe profit: Were Lions (2.82M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (56%) | Heavy (97%) | 6.70M | 3.32M | 337k | 2.98M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (64%) | Heavy (80%) | 6.68M | 3.35M | 281k | 3.07M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (52%) | Light (60%) | 6.67M | 4.13M | 228k | 3.90M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (68%) | Light (74%) | 6.58M | 3.14M | 292k | 2.84M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (58%) | Heavy (85%) | 6.13M | 2.07M | 322k | 1.75M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (55%) | Light (71%) | 5.70M | 3.47M | 263k | 3.21M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | Light (69%) | 5.44M | 2.70M | 268k | 2.43M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (54%) | Heavy (92%) | 3.94M | 2.38M | 308k | 2.07M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (64%) | Light (58%) | 3.08M | 1.86M | 205k | 1.66M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (122%) | Heavy (128%) | 5.20M | 3.00M | 421k | 2.57M | 3.1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (97%) | Heavy (105%) | 5.12M | 3.03M | 351k | 2.68M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (90%) | Heavy (108%) | 4.71M | 2.63M | 359k | 2.27M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (110%) | Heavy (124%) | 4.32M | 2.83M | 396k | 2.43M | 3.6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (114%) | Too heavy (163%) | 4.16M | 2.38M | 732k | 1.64M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (93%) | Heavy (99%) | 3.98M | 2.45M | 301k | 2.15M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (93%) | Heavy (93%) | 3.70M | 2.53M | 357k | 2.17M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; most profit with pulls of up to 6: 2.20M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (92%) | Light (61%) | 877k | 528k | 143k | 386k | 2.4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes only 50% of death and ice damage: fire or energy spells fit better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, physical 3%, ice 8%), with Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Asura Mirror (5.41M). Best safe profit: Were Lions (2.83M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (52%) | Heavy (95%) | 6.85M | 3.39M | 331k | 3.06M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (59%) | Heavy (78%) | 6.78M | 3.40M | 274k | 3.13M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (64%) | Light (73%) | 6.73M | 3.21M | 288k | 2.92M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (48%) | Light (58%) | 6.67M | 4.13M | 222k | 3.91M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (54%) | Heavy (84%) | 6.30M | 2.12M | 320k | 1.80M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (213%) | Too heavy (309%) | 7.62M | 4.44M | 2.07M | 2.37M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (193%) | Too heavy (236%) | 7.23M | 4.42M | 1.49M | 2.93M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (243%) | Too heavy (274%) | 7.06M | 4.48M | 1.78M | 2.70M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (336%) | Too heavy (368%) | 6.20M | 4.93M | 2.62M | 2.31M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (372%) | Too heavy (483%) | 5.68M | 3.13M | 3.69M | -565k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 94k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (328%) | Too heavy (319%) | 5.35M | 3.62M | 2.16M | 1.46M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (354%) | Too heavy (402%) | 5.16M | 3.26M | 2.93M | 324k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (229%) | Too heavy (183%) | 4.26M | 687k | 980k | -293k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: 80k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (326%) | Too heavy (376%) | 4.13M | 2.09M | 2.68M | -583k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 25k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (399%) | Too heavy (487%) | 3.51M | 1.87M | 3.76M | -1.89M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -458k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, physical 3%, ice 8%), with Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Asura Mirror (5.50M). Best safe profit: Were Lions (2.98M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (55%) | Heavy (78%) | 7.01M | 3.52M | 273k | 3.25M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (49%) | Heavy (92%) | 6.90M | 3.42M | 325k | 3.09M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (60%) | Light (72%) | 6.89M | 3.28M | 285k | 3.00M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (45%) | Light (56%) | 6.70M | 4.15M | 218k | 3.93M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (51%) | Heavy (83%) | 6.52M | 2.20M | 315k | 1.88M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (201%) | Too heavy (303%) | 7.78M | 4.53M | 2.04M | 2.49M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (181%) | Too heavy (232%) | 7.39M | 4.52M | 1.46M | 3.06M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (229%) | Too heavy (269%) | 7.20M | 4.57M | 1.75M | 2.82M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (316%) | Too heavy (362%) | 6.35M | 5.05M | 2.59M | 2.45M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (350%) | Too heavy (477%) | 5.83M | 3.21M | 3.67M | -459k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 145k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (309%) | Too heavy (313%) | 5.47M | 3.70M | 2.13M | 1.57M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (333%) | Too heavy (397%) | 5.30M | 3.34M | 2.91M | 430k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (215%) | Too heavy (179%) | 4.35M | 701k | 951k | -249k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: 90k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (307%) | Too heavy (371%) | 4.24M | 2.15M | 2.66M | -509k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 62k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (376%) | Too heavy (480%) | 3.60M | 1.92M | 3.74M | -1.82M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -418k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, physical 3%, ice 8%), with Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Asura Mirror (5.48M). Best safe profit: Were Lions (3.15M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (46%) | Heavy (93%) | 7.22M | 3.57M | 328k | 3.25M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | Heavy (76%) | 7.09M | 3.56M | 268k | 3.29M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (56%) | Light (71%) | 7.07M | 3.37M | 283k | 3.09M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (42%) | Light (53%) | 6.66M | 4.12M | 212k | 3.91M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (48%) | Heavy (81%) | 6.59M | 2.22M | 311k | 1.91M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (189%) | Too heavy (301%) | 8.04M | 4.69M | 2.05M | 2.64M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (171%) | Too heavy (228%) | 7.54M | 4.61M | 1.44M | 3.17M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (216%) | Too heavy (265%) | 7.38M | 4.69M | 1.75M | 2.94M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (298%) | Too heavy (356%) | 6.49M | 5.16M | 2.58M | 2.59M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (331%) | Too heavy (472%) | 5.99M | 3.30M | 3.67M | -369k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 197k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (292%) | Too heavy (309%) | 5.60M | 3.78M | 2.12M | 1.67M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (315%) | Too heavy (390%) | 5.41M | 3.42M | 2.89M | 525k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (203%) | Too heavy (177%) | 4.46M | 720k | 941k | -221k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: 101k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (290%) | Too heavy (364%) | 4.32M | 2.19M | 2.63M | -438k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 98k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (355%) | Too heavy (473%) | 3.68M | 1.96M | 3.71M | -1.75M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -378k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, physical 3%, ice 8%), with Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Were Hyenas (7.04M). Best safe profit: Were Hyenas (4.15M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | Light (54%) | 7.04M | 4.36M | 208k | 4.15M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (43%) | Heavy (92%) | 7.40M | 3.67M | 324k | 3.34M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (49%) | Light (74%) | 7.16M | 3.59M | 263k | 3.33M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (53%) | Light (69%) | 7.16M | 3.41M | 278k | 3.13M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (45%) | Heavy (78%) | 6.59M | 2.22M | 305k | 1.92M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (179%) | Too heavy (297%) | 8.23M | 4.79M | 2.02M | 2.77M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (162%) | Too heavy (225%) | 7.73M | 4.73M | 1.42M | 3.30M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (204%) | Too heavy (261%) | 7.55M | 4.79M | 1.72M | 3.07M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (283%) | Too heavy (351%) | 6.63M | 5.28M | 2.55M | 2.73M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (313%) | Too heavy (465%) | 6.13M | 3.37M | 3.64M | -264k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 246k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (276%) | Too heavy (304%) | 5.71M | 3.86M | 2.09M | 1.77M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (298%) | Too heavy (385%) | 5.54M | 3.50M | 2.87M | 629k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (192%) | Too heavy (175%) | 4.58M | 738k | 921k | -183k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit with pulls of up to 2: 131k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (275%) | Too heavy (359%) | 4.42M | 2.24M | 2.61M | -364k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 135k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (336%) | Too heavy (466%) | 3.77M | 2.01M | 3.69M | -1.68M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -341k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, physical 3%, ice 8%), with Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Were Hyenas (7.37M). Best safe profit: Were Hyenas (4.36M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (37%) | Light (55%) | 7.37M | 4.56M | 202k | 4.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (41%) | Heavy (89%) | 7.47M | 3.70M | 318k | 3.38M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (46%) | Light (73%) | 7.40M | 3.71M | 262k | 3.45M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | Light (68%) | 7.28M | 3.47M | 275k | 3.19M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (42%) | Heavy (78%) | 6.82M | 2.30M | 303k | 1.99M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (170%) | Too heavy (292%) | 8.41M | 4.90M | 1.99M | 2.91M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (153%) | Too heavy (220%) | 7.87M | 4.81M | 1.39M | 3.42M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (194%) | Too heavy (257%) | 7.71M | 4.90M | 1.70M | 3.20M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (269%) | Too heavy (345%) | 6.78M | 5.39M | 2.52M | 2.87M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (298%) | Too heavy (457%) | 6.26M | 3.45M | 3.60M | -157k | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: 302k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (262%) | Too heavy (299%) | 5.83M | 3.94M | 2.06M | 1.88M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (283%) | Too heavy (380%) | 5.68M | 3.58M | 2.85M | 735k | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (182%) | Too heavy (172%) | 4.66M | 752k | 892k | -140k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit with pulls of up to 2: 169k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (261%) | Too heavy (354%) | 4.53M | 2.30M | 2.59M | -290k | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: 171k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (319%) | Too heavy (459%) | 3.85M | 2.05M | 3.66M | -1.60M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes only 54% of death and ice damage: fire or energy spells fit better; most profit one group at a time: -299k/h |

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
