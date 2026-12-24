# King Aslan instanced hunts: druid (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo druid makes in each one, 50 levels at a time, with the same model as the [public guides](../game_mechanics.md#how-the-numbers-are-made), adapted to a druid and calibrated on two tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical druid handles safely: 50: none safe; 100: 1.02M (Ancient Scarab); 150: 1.23M (West Oramond); 200: 2.10M (Hero Fortress); 250: 2.30M (Hero Fortress); 300: 2.61M (Hero Fortress); 400: 2.69M (Hero Fortress); 500: 2.85M (Hero Fortress); 600: 4.89M (Asura Mirror); 800: 5.31M (Asura Mirror); 1000: 5.89M (Prison -3).
- **Danger:** a druid has about a third of a knight's health, but `exura vita` heals most of it every second, and Danger counts that. Instances that hit too hard are marked **Hard** (your health drops 40% to 80% in the worst round, heals counted) or **Deadly**. They stay in the tables: more levels, protection imbuements or a team make them easier. The tested druid hunted the Hero instance at about levels 215 to 227, where it shows as Safe (about 28% at 200).
- **Element presets:** the numbers use an **ice** macro. Where an instance's monsters take clearly more earth, the Notes say so: switch to an earth preset there (Forked Thorns `exevo fur tera`, Strong Terra Strike `exori gran tera`, stone shower rune). In the tested Hero hunts (Heroes take 90% ice, 50% earth) trading Forked Thorns for Strong Ice Wave gave 17% more kills and 28% fewer supplies per kill.
- **Positioning:** the numbers assume at most 4 monsters next to you (a half box against a wall holds 5, a corner box 3). Kiting (walking with the pull behind you) takes less damage than any box: use it where an instance shows as Hard.
- **The macro the numbers use** (King Aslan's macro helper, 5 attack slots):
  1. Eternal Winter (`exevo gran mas frigo`) on 6+ (from level 60), first.
  2. Forked Glacier (`exevo fur frigo`) on 1+ (from 90), first.
  3. Strong Ice Wave (`exevo gran frigo hur`) on 1+ (from 40), first; the tested druid had its Wheel of Destiny upgrade.
  4. Avalanche rune on 2+, second (64 gold each, counted in the supplies).
  5. Strong Ice Strike (`exori gran frigo`) on 1+ (from 80), fifth. Below 90, Ice Strike (`exori frigo`) on 1+ fills the free slot.
  - Stance: Elemental Synthesis (`utito dru`): 10% of your magic level added to ice and earth.
  - Healing: `exura` at 90% health, `exura gran` at 80%, `exura vita` at 60%; great mana potion at 70% mana, strong health potion at 50% health. Spells go whenever they're ready and potions pay for the rest, with no cap, so **Profit/h can be negative**.
- **Staff shots give mana since 15.25** (about 32k mana an hour with a dream blossom staff), so a druid's supplies stay well below a knight's in the same instance.
- **No imbuements in the numbers** (as the tested hunts), no Magic Shield. A cheap imbuement set worth adding: Basic Vampirism (5% life leech) and Basic Void (3% mana leech) on the weapon, Basic Void on the helmet; it lowers the supplies, not the XP.
- **Loot is NPC prices only.** King Aslan's Market is thin and its prices differ a lot from Global's, so only what NPCs pay is counted. Items no NPC buys count as zero: selling them on the Market adds to Profit/h. King Aslan drops **twice** Global's loot, and Loot/h counts that.
- **Calibrated on real hunts:** the guide splits each kill into fighting and walking + looting. On five tested Hero hunts (levels about 223 to 340), the real fights were 1.6 times faster than the model's near level 220 and 2.05 times faster from 300 (a straight line between, flat outside: gear, Wheel and macros add damage the model doesn't track), and walking + looting takes 0.5 seconds a kill (area looting, a dense private instance; the model counts about 2.7). So instances with long fights (monsters with a lot of health) get a smaller boost than Hero's short ones. Hero hunts alone can't tell the two apart, so the 0.5 is the value that fits the five vocations' hunts best. Kills, XP, loot and supplies per hour follow, as far as the respawn allows; the five hunts land within 11% of the guide. Supplies per kill are cut to 82%.
- **Raw XP** is the monsters' base experience, before King Aslan's experience rate and any bonus.

## The numbers in this guide
How the model works: [Game mechanics](../game_mechanics.md#how-the-numbers-are-made). What this guide adds:

- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical druid: magic level 95 at 200, then about one level per 25 (100 at 300, 108 at 500, 120 at 1000), the public estimates' mage gear with a spellbook, the Wheel of Destiny's health, a dream blossom staff from 80 and no imbuements (as the tested hunts). Spell damage uses Canary's formulas (King Aslan runs on Canary); Forked Glacier, too new for Canary, uses its TibiaWiki base power the same way; Strong Ice Wave's strength with the Wheel upgrade is fitted on the two tested hunts. Area spells hit the whole pull; Forked Glacier chains to 7 monsters.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) with 10 monsters (or as many as the spawns let you gather) on you (4 in melee, the rest from range, in the instance's usual mix): each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura vita`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health (at most 4 monsters next to you: a half box against a wall holds 5, a corner box 3). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- **Steady** is the damage you take an hour against your strongest heal spell cast every second (100%: it heals non-stop just to keep up; above that, potions cover the rest). **Light** is up to 75%, **Heavy** up to 150%, **Too heavy** above: even the spell and a potion every second barely keep up.
- Each band shows the instances suggested from its level, plus the 5 best Safe or Hard ones suggested for lower levels (the menu's level is a suggested minimum, not a limit), all at the band's first level. Your character is stronger at the end of the band.
- **From level 400 the numbers are pessimistic.** The typical druid has none of the late-game defences (Wheel of Destiny perks, tiered gear from the Forge, protection imbuements, a full gem setup), so it takes far more damage than a real character there and pays it in potions. Compare instances with each other rather than trusting the gold.

## Suggested minimum levels
The level each instance shows in the menu is a suggested minimum, not a limit. The menu's first bracket says 0-150; this guide starts it at 50, which comes fast on King Aslan.

- From level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- From level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- From level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- From level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- From level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Tested hunts
- **Hero Fortress** (the Hero instance), level ~215 to 220, magic level 83, 12.8 minutes, December 2026, with Forked Thorns (earth) in the macro: 323 kills (Hero 136, Vicious Squire 112, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1,512 an hour, **1.69M raw XP an hour** (exactly the kills times TibiaWiki's experience), 206k supplies (137 a kill) and 401k healing an hour; the loot was worth about 580k an hour at NPC prices (no grapes or great health potions picked up). Half boxes, no imbuements, Elemental Synthesis.
- **Hero Fortress again**, the same druid right after, level ~220 to 227, 10.8 minutes, with Strong Ice Wave (and its Wheel upgrade) in Forked Thorns' place: 320 kills (Hero 134, Vicious Squire 109, Renegade Knight 47, Vile Grandmaster 27, Lich 3) = 1,770 an hour, **1.98M raw XP an hour**, 174k supplies (98 a kill) and 432k healing an hour; loot about 614k an hour at NPC prices. The model before calibration, at 222: 694 kills an hour and 131 gold of supplies a kill. This hunt sets the level-220 point of the pace and the supplies; the first one checks them.
- **Hero Fortress at level 300** (magic level 92), December 9, 12.9 minutes, the macro above: 443 kills (Hero 183, Vicious Squire 158, Renegade Knight 62, Vile Grandmaster 36, Lich 4) = 2,068 an hour, **2.31M raw XP an hour**, 204k supplies (98 a kill) and 425k healing an hour; loot about 800k an hour at NPC prices. The model before calibration, at 300: 738 kills an hour and 111 gold of supplies a kill. This hunt sets the level-300 point.
- For comparison, in the same instance: a level 214 to 225 sorcerer about 1.9M raw XP an hour with 82k supplies, a level 235 knight 1.70M (1.96M with Blood Rage) (the other guides).

## Levels 50–100

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Glacial Rod (65: ice, magic level +1) or Muck Rod (65: earth, +1), then Dream Blossom Staff (80: energy, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) or Spellbook of Dark Mysteries (80: +3); an elemental robe (50: +8% against one element, −8% against another) or Calopteryx Cape (80: magic level +1, ice 5%); Batwing Hat (50: magic level +1), then Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Underworld Rod, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, elemental boots.
- **Impact:** Spellbook of Warding to Spellbook of Dark Mysteries is magic level +2, about +3.2% spell damage at level 80 (magic level 58).

No instance is safe for the typical druid at 50; the least dangerous: Cyclop Edron (44% of your health in the worst round).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (67%) | Light (16%) | 801k | 410k | 125k | 286k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (55%) | Light (9%) | 706k | 507k | 100k | 408k | 3.5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Hard (44%) | Light (8%) | 409k | 125k | 84k | 40k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (826%) | Heavy (150%) | 1.97M | 1.22M | 733k | 483k | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (105%) | Light (37%) | 1.08M | 569k | 233k | 336k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (653%) | Heavy (126%) | 896k | 474k | 677k | -203k | 2.2 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; most profit one group at a time: -94k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (153%) | Light (36%) | 814k | 0 | 292k | -292k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -38k/h |

## Levels 100–150

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Glacial Rod (65: ice, magic level +1) or Muck Rod (65: earth, +1), then Dream Blossom Staff (80: energy, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) or Spellbook of Dark Mysteries (80: +3); an elemental robe (50: +8% against one element, −8% against another) or Calopteryx Cape (80: magic level +1, ice 5%); Batwing Hat (50: magic level +1), then Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Underworld Rod, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, elemental boots.
- **Impact:** Spellbook of Warding to Spellbook of Dark Mysteries is magic level +2, about +3.2% spell damage at level 80 (magic level 58).

Best safe XP: Ancient Scarab (1.02M). Best safe profit: Stonerefiner (467k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (37%) | Light (8%) | 1.02M | 523k | 118k | 405k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (29%) | Light (3%) | 792k | 569k | 114k | 455k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (23%) | Light (3%) | 511k | 156k | 79k | 77k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 4: 103k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (58%) | Light (18%) | 1.56M | 823k | 214k | 609k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (78%) | Light (21%) | 1.25M | 0 | 276k | -276k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -3k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (439%) | Heavy (82%) | 2.94M | 1.82M | 471k | 1.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (339%) | Light (74%) | 1.71M | 902k | 506k | 396k | 2.2 | Gazer Spectre 100%; most profit with pulls of up to 3: 432k/h |

## Levels 150–200

**Gear**

- **Realistic:** Dream Blossom Staff, then Deepling Ceremonial Dagger (180: ice, magic level +1, 2 slots); Spellbook of Vigilance (130: +3, earth 3%), Book of Lies (150: +4, 1 slot) or Spirit Guide (180: +4, energy 6%); Royal Scale Robe (100: +2, fire 5%), Furious Frock (130: +2) or Dream Shroud (180: +3, energy 10%); keep the Yalahari Mask (+2, 1 slot for Void; Gill Gugel also gives +2 but has no imbuement slot); Gill Legs (150: +1) or Soulful Legs (180: +1, holy 8%); Make-Do Boots (150: +1, ice 6%) or Pair of Dreamwalkers (180: +1, earth 8%); Foxtail Amulet (100: physical 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), The Curse Spreads mission), Butterfly Ring.
- **Cheap:** keep your 50–120 gear: Dream Blossom Staff, Spellbook of Dark Mysteries, Calopteryx Cape, Yalahari Mask, Oriental Shoes, Butterfly Ring.
- **Impact:** every magic level from gear is about +1.1% spell damage at level 150 (magic level 85); a full set of +2 and +3 pieces adds about +10.8%.

Best safe XP: West Oramond (1.23M). Best safe profit: Stonerefiner (703k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (40%) | Light (15%) | 1.23M | 600k | 201k | 400k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (20%) | Light (3%) | 1.09M | 781k | 89k | 692k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (26%) | Light (6%) | 1.06M | 545k | 109k | 436k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (16%) | Light (2%) | 586k | 179k | 68k | 111k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (42%) | Light (14%) | 1.89M | 997k | 195k | 802k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (55%) | Light (17%) | 1.50M | 0 | 256k | -256k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (194%) | Light (38%) | 2.38M | 1.81M | 303k | 1.50M | 4.0 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (355%) | Light (64%) | 2.17M | 1.17M | 420k | 748k | 3.5 | Ripper Spectre 59%, Arachnophobica 41%; most profit with pulls of up to 4: 775k/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (435%) | Heavy (121%) | 697k | 210k | 1.06M | -850k | 4.1 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -468k/h |

## Levels 200–250

**Gear**

- **Realistic:** Rod of Destruction (200: ice, 2 slots), Cobra Rod (220: earth, magic level +2) or Deepling Fork (230: ice, +2), then Naga Rod (250: ice, +2, ice magic level +1) or Lion Rod (270: +2); an elemental raiment (200: +4, +8% against one element, −8% against another), Bear Skin (230: +4, earth 11%) or Stoic Iks Cuirass (250: +4, death 5%); Gnome Helmet (200: +2, 2 slots) or Eldritch Hood (250: +2, earth 7%, 2 slots); Gnome Legs (200: +2, energy 7%) or Midnight Sarong (250: +2, ice 7%); Mutant Bone Boots (250: +1, death 3%); Creamy Grimoire (200: +3, Magic Shield +150 and +3%) or Lion Spellbook (220: +4, physical 3%, ice 7%).
- **Cheap:** Deepling Ceremonial Dagger, Spirit Guide, Dream Shroud, Yalahari Mask, Gill Legs, Make-Do Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** a +4 armor over a +2 one is about +1.8% spell damage at level 250 (magic level 98).

Best safe XP: Hero Fortress (2.10M). Best safe profit: Hero Fortress (927k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (32%) | Light (12%) | 2.10M | 1.11M | 181k | 927k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (28%) | Light (12%) | 1.23M | 601k | 154k | 447k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (19%) | Light (5%) | 1.13M | 579k | 100k | 479k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (14%) | Light (2%) | 1.06M | 762k | 91k | 671k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (12%) | Light (2%) | 644k | 196k | 49k | 148k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (43%) | Light (16%) | 313k | 0 | 44k | -44k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (140%) | Light (34%) | 2.72M | 2.06M | 291k | 1.77M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (259%) | Light (56%) | 2.46M | 1.33M | 388k | 938k | 3.5 | Ripper Spectre 59%, Arachnophobica 41%; most profit with pulls of up to 4: 970k/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Deadly (340%) | Heavy (109%) | 832k | 251k | 971k | -721k | 4.1 | **more than one potion a second: not huntable like this**; Burster Spectre 100%; takes 30% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -348k/h |

## Levels 250–300

**Gear**

- **Realistic:** Rod of Destruction (200: ice, 2 slots), Cobra Rod (220: earth, magic level +2) or Deepling Fork (230: ice, +2), then Naga Rod (250: ice, +2, ice magic level +1) or Lion Rod (270: +2); an elemental raiment (200: +4, +8% against one element, −8% against another), Bear Skin (230: +4, earth 11%) or Stoic Iks Cuirass (250: +4, death 5%); Gnome Helmet (200: +2, 2 slots) or Eldritch Hood (250: +2, earth 7%, 2 slots); Gnome Legs (200: +2, energy 7%) or Midnight Sarong (250: +2, ice 7%); Mutant Bone Boots (250: +1, death 3%); Creamy Grimoire (200: +3, Magic Shield +150 and +3%) or Lion Spellbook (220: +4, physical 3%, ice 7%).
- **Cheap:** Deepling Ceremonial Dagger, Spirit Guide, Dream Shroud, Yalahari Mask, Gill Legs, Make-Do Boots, Foxtail Amulet, Butterfly Ring.
- **Impact:** a +4 armor over a +2 one is about +1.8% spell damage at level 250 (magic level 98).

Best safe XP: Hero Fortress (2.30M). Best safe profit: Hero Fortress (1.02M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (26%) | Light (12%) | 2.30M | 1.21M | 190k | 1.02M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (23%) | Light (12%) | 1.36M | 663k | 157k | 505k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (15%) | Light (5%) | 1.22M | 627k | 101k | 526k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (12%) | Light (2%) | 1.13M | 811k | 96k | 715k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (10%) | Light (2%) | 693k | 211k | 42k | 169k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Hard (46%) | Light (15%) | 2.20M | 1.71M | 226k | 1.49M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (372%) | Heavy (126%) | 4.22M | 1.68M | 1.12M | 567k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (175%) | Light (63%) | 3.71M | 2.26M | 456k | 1.80M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Deadly (83%) | Light (34%) | 3.67M | 1.53M | 299k | 1.23M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (184%) | Light (60%) | 3.48M | 1.73M | 434k | 1.30M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (352%) | Heavy (101%) | 3.40M | 1.72M | 658k | 1.06M | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (184%) | Light (75%) | 3.29M | 1.11M | 517k | 591k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (178%) | Heavy (87%) | 3.24M | 1.60M | 550k | 1.05M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (222%) | Light (75%) | 2.72M | 1.22M | 487k | 730k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (168%) | Light (71%) | 2.59M | 1.24M | 516k | 725k | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit with pulls of up to 4: 761k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Deadly (89%) | Light (43%) | 2.16M | 1.41M | 400k | 1.01M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (153%) | Light (53%) | 1.63M | 750k | 362k | 388k | 2.9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (92%) | Light (33%) | 1.31M | 836k | 301k | 535k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (106%) | Light (56%) | 833k | 498k | 456k | 42k | 3.1 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower; most profit with pulls of up to 4: 86k/h |

## Levels 300–350

**Gear**

- **Realistic:** Falcon Rod (300: earth, magic level +3), Inferniarch Rod (300: +3, earth magic level +1) or Amber Rod (330: ice, +2, ice magic level +2); Eldritch Tome (300: +4, earth magic level +1, Magic Shield +80 and +8%) or Stag Scrolls (350: +5); Midnight Tunic (300: +4, physical 3%) or Mystical Dragon Robe (300: +3, earth magic level +1, fire 12%); Falcon Circlet (300: +2, fire 9%, 2 slots); Mutant Bone Kilt (300: +2, physical 3%); Stag Boots (350: +1, earth magic level +1, energy 8%).
- **Cheap:** Naga Rod, Lion Spellbook, Bear Skin, Gnome Helmet, Gnome Legs, Mutant Bone Boots.
- **Impact:** Lion Spellbook to Stag Scrolls is magic level +1, about +0.8% at level 350; Powerful Epiphany (+4) gives about +3.3%, so spend on imbuements first.

Best safe XP: Hero Fortress (2.61M). Best safe profit: Iksupan (1.77M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (22%) | Light (13%) | 2.61M | 1.37M | 204k | 1.17M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (39%) | Light (16%) | 2.59M | 2.02M | 245k | 1.77M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (19%) | Light (13%) | 1.53M | 744k | 167k | 576k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (13%) | Light (5%) | 1.36M | 696k | 106k | 590k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | Light (2%) | 1.22M | 879k | 104k | 775k | 3.3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (8%) | Light (2%) | 743k | 227k | 45k | 182k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; takes 93% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 4: 202k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (69%) | Light (38%) | 4.28M | 1.78M | 334k | 1.45M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (73%) | Light (48%) | 2.58M | 1.68M | 446k | 1.23M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (76%) | Light (37%) | 1.54M | 982k | 337k | 644k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (313%) | Heavy (137%) | 4.90M | 1.96M | 1.21M | 753k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (146%) | Light (70%) | 4.37M | 2.66M | 505k | 2.15M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (154%) | Light (65%) | 4.05M | 2.01M | 478k | 1.53M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (295%) | Heavy (110%) | 3.94M | 1.99M | 674k | 1.32M | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (154%) | Heavy (82%) | 3.84M | 1.29M | 574k | 719k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (148%) | Heavy (96%) | 3.81M | 1.89M | 612k | 1.27M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (186%) | Heavy (84%) | 3.23M | 1.45M | 548k | 901k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (141%) | Heavy (78%) | 3.05M | 1.46M | 578k | 884k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit with pulls of up to 4: 940k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (127%) | Light (60%) | 1.96M | 902k | 410k | 492k | 2.9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (88%) | Light (63%) | 1.00M | 599k | 512k | 87k | 3.1 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower; most profit with pulls of up to 4: 135k/h |

## Levels 350–400

**Gear**

- **Realistic:** Falcon Rod (300: earth, magic level +3), Inferniarch Rod (300: +3, earth magic level +1) or Amber Rod (330: ice, +2, ice magic level +2); Eldritch Tome (300: +4, earth magic level +1, Magic Shield +80 and +8%) or Stag Scrolls (350: +5); Midnight Tunic (300: +4, physical 3%) or Mystical Dragon Robe (300: +3, earth magic level +1, fire 12%); Falcon Circlet (300: +2, fire 9%, 2 slots); Mutant Bone Kilt (300: +2, physical 3%); Stag Boots (350: +1, earth magic level +1, energy 8%).
- **Cheap:** Naga Rod, Lion Spellbook, Bear Skin, Gnome Helmet, Gnome Legs, Mutant Bone Boots.
- **Impact:** Lion Spellbook to Stag Scrolls is magic level +1, about +0.8% at level 350; Powerful Epiphany (+4) gives about +3.3%, so spend on imbuements first.

Best safe XP: Iksupan (2.64M). Best safe profit: Iksupan (1.82M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (34%) | Light (16%) | 2.64M | 2.06M | 240k | 1.82M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (19%) | Light (12%) | 2.61M | 1.37M | 203k | 1.17M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (17%) | Light (12%) | 1.55M | 754k | 168k | 586k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (11%) | Light (4%) | 1.34M | 684k | 112k | 572k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (9%) | Light (2%) | 1.25M | 896k | 114k | 783k | 3.3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (58%) | Light (36%) | 4.37M | 1.82M | 331k | 1.49M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (78%) | Light (35%) | 3.52M | 2.68M | 327k | 2.35M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (62%) | Light (46%) | 2.63M | 1.71M | 441k | 1.27M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (65%) | Light (36%) | 1.64M | 1.05M | 379k | 666k | 1.7 | Fury 100%; takes 70% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit with pulls of up to 2: 698k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (74%) | Light (61%) | 1.04M | 621k | 499k | 122k | 3.1 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; takes only 54% of ice damage: kills go slower; most profit with pulls of up to 4: 171k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (269%) | Heavy (133%) | 5.06M | 2.02M | 1.17M | 846k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; takes 83% of ice damage but 110% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (125%) | Light (67%) | 4.46M | 2.72M | 494k | 2.22M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (132%) | Light (63%) | 4.17M | 2.07M | 471k | 1.60M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (254%) | Heavy (105%) | 3.99M | 2.02M | 643k | 1.38M | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (131%) | Heavy (80%) | 3.97M | 1.34M | 566k | 773k | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (127%) | Heavy (93%) | 3.93M | 1.95M | 599k | 1.35M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (160%) | Heavy (81%) | 3.31M | 1.49M | 534k | 951k | 3.1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (120%) | Heavy (76%) | 3.16M | 1.51M | 565k | 949k | 2.9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit with pulls of up to 4: 973k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (109%) | Light (58%) | 2.01M | 928k | 401k | 526k | 2.9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 400–450

**Gear**

- **Realistic:** Soulhexer (400: ice, magic level +4) or Crypt Jaw (450: +4); Arboreal Tome (400: +5, ice magic level +1, energy 6%); Soulshroud (400: +4, death 10%, 2 slots); Arboreal Crown (400: +3, ice 9%, 2 slots); Soulstrider (400: +3, fire 10%); Sanguine Galoshes (500: +2, speed +10, fire 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Hero Fortress (2.69M). Best safe profit: Iksupan (1.86M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (17%) | Light (12%) | 2.69M | 1.42M | 201k | 1.22M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (50%) | Light (36%) | 4.60M | 1.92M | 322k | 1.59M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (68%) | Light (35%) | 3.76M | 2.86M | 318k | 2.54M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (80%) | Light (55%) | 3.29M | 1.74M | 406k | 1.33M | 2.2 | Gazer Spectre 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (53%) | Light (46%) | 2.80M | 1.82M | 434k | 1.38M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (124%) | Light (73%) | 4.81M | 2.41M | 477k | 1.94M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (133%) | Light (67%) | 4.64M | 2.21M | 484k | 1.73M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (231%) | Heavy (112%) | 3.98M | 2.29M | 855k | 1.44M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (172%) | Heavy (96%) | 3.50M | 1.95M | 621k | 1.33M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (177%) | Heavy (78%) | 3.33M | 2.27M | 548k | 1.72M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (186%) | Heavy (79%) | 3.32M | 1.97M | 496k | 1.47M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (107%) | Heavy (80%) | 3.23M | 1.95M | 498k | 1.46M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (178%) | Heavy (88%) | 3.19M | 1.96M | 512k | 1.45M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (210%) | Heavy (111%) | 3.13M | 2.05M | 814k | 1.24M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (217%) | Heavy (145%) | 3.06M | 1.75M | 1.29M | 459k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (125%) | Light (54%) | 2.41M | 1.45M | 426k | 1.03M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (176%) | Heavy (86%) | 177k | 107k | 755k | -649k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -363k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realistic:** Soulhexer (400: ice, magic level +4) or Crypt Jaw (450: +4); Arboreal Tome (400: +5, ice magic level +1, energy 6%); Soulshroud (400: +4, death 10%, 2 slots); Arboreal Crown (400: +3, ice 9%, 2 slots); Soulstrider (400: +3, fire 10%); Sanguine Galoshes (500: +2, speed +10, fire 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Hero Fortress (2.76M). Best safe profit: Iksupan (1.87M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (15%) | Light (11%) | 2.76M | 1.46M | 193k | 1.26M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (45%) | Light (34%) | 4.65M | 1.94M | 314k | 1.62M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (60%) | Light (33%) | 3.76M | 2.86M | 311k | 2.55M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (70%) | Light (52%) | 3.29M | 1.74M | 393k | 1.34M | 2.2 | Gazer Spectre 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (46%) | Light (44%) | 2.81M | 1.83M | 424k | 1.40M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (110%) | Light (71%) | 4.98M | 2.50M | 469k | 2.03M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (117%) | Light (65%) | 4.79M | 2.28M | 478k | 1.81M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (205%) | Heavy (109%) | 4.10M | 2.36M | 812k | 1.55M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (153%) | Heavy (93%) | 3.57M | 1.99M | 581k | 1.41M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (157%) | Heavy (76%) | 3.46M | 2.36M | 540k | 1.82M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (165%) | Heavy (76%) | 3.38M | 2.00M | 482k | 1.52M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (94%) | Heavy (77%) | 3.33M | 2.01M | 487k | 1.52M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (158%) | Heavy (85%) | 3.25M | 2.00M | 499k | 1.50M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (186%) | Heavy (108%) | 3.21M | 2.11M | 760k | 1.35M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (193%) | Heavy (141%) | 3.16M | 1.80M | 1.24M | 564k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (111%) | Light (52%) | 2.47M | 1.49M | 418k | 1.07M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (157%) | Heavy (83%) | 177k | 107k | 713k | -606k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -357k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realistic:** Soulhexer (400: ice, magic level +4) or Crypt Jaw (450: +4); Arboreal Tome (400: +5, ice magic level +1, energy 6%); Soulshroud (400: +4, death 10%, 2 slots); Arboreal Crown (400: +3, ice 9%, 2 slots); Soulstrider (400: +3, fire 10%); Sanguine Galoshes (500: +2, speed +10, fire 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Hero Fortress (2.85M). Best safe profit: Iksupan (1.88M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | Light (11%) | 2.85M | 1.50M | 188k | 1.32M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (41%) | Light (33%) | 4.73M | 1.97M | 308k | 1.66M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (53%) | Light (31%) | 3.76M | 2.86M | 304k | 2.55M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Hard (62%) | Light (54%) | 3.69M | 1.95M | 458k | 1.50M | 2.2 | Gazer Spectre 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (42%) | Light (42%) | 2.85M | 1.85M | 416k | 1.44M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (98%) | Light (68%) | 5.06M | 2.54M | 456k | 2.08M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (105%) | Light (63%) | 4.90M | 2.34M | 466k | 1.87M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (184%) | Heavy (107%) | 4.23M | 2.44M | 769k | 1.67M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (137%) | Heavy (91%) | 3.70M | 2.06M | 572k | 1.49M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (141%) | Light (73%) | 3.54M | 2.41M | 527k | 1.88M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (148%) | Light (74%) | 3.45M | 2.05M | 470k | 1.58M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Deadly (84%) | Heavy (76%) | 3.44M | 2.08M | 478k | 1.60M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (142%) | Heavy (84%) | 3.40M | 2.09M | 494k | 1.60M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (167%) | Heavy (105%) | 3.31M | 2.17M | 708k | 1.46M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (173%) | Heavy (138%) | 3.28M | 1.88M | 1.20M | 675k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (99%) | Light (51%) | 2.55M | 1.54M | 412k | 1.13M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (140%) | Heavy (81%) | 177k | 107k | 686k | -579k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -350k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realistic:** Soulhexer (400: ice, magic level +4) or Crypt Jaw (450: +4); Arboreal Tome (400: +5, ice magic level +1, energy 6%); Soulshroud (400: +4, death 10%, 2 slots); Arboreal Crown (400: +3, ice 9%, 2 slots); Soulstrider (400: +3, fire 10%); Sanguine Galoshes (500: +2, speed +10, fire 8%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impact:** the numbers here assume the 200 band's armor, so every magic level and protection on top is extra.

Best safe XP: Asura Mirror (4.87M). Best safe profit: Iksupan (1.90M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (37%) | Light (32%) | 4.87M | 2.03M | 306k | 1.72M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (73%) | Light (47%) | 5.20M | 3.22M | 346k | 2.87M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (77%) | Light (59%) | 4.98M | 3.03M | 453k | 2.58M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (79%) | Heavy (83%) | 4.37M | 2.16M | 550k | 1.61M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 63% of ice damage but 114% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (47%) | Light (30%) | 3.76M | 2.86M | 298k | 2.56M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (76%) | Light (73%) | 3.52M | 2.13M | 469k | 1.66M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (89%) | Light (67%) | 5.20M | 2.61M | 447k | 2.16M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (95%) | Light (62%) | 5.05M | 2.41M | 461k | 1.95M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (167%) | Heavy (104%) | 4.35M | 2.51M | 725k | 1.78M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (124%) | Heavy (88%) | 3.78M | 2.11M | 558k | 1.55M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (128%) | Light (72%) | 3.66M | 2.50M | 520k | 1.98M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (134%) | Light (71%) | 3.52M | 2.09M | 459k | 1.63M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (128%) | Heavy (80%) | 3.45M | 2.12M | 477k | 1.64M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (152%) | Heavy (102%) | 3.41M | 2.23M | 658k | 1.57M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (157%) | Heavy (134%) | 3.37M | 1.93M | 1.15M | 778k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (89%) | Light (50%) | 2.64M | 1.60M | 409k | 1.19M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (127%) | Heavy (79%) | 177k | 107k | 676k | -570k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -345k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Sanguine Rod (600: earth, magic level +4, ice and earth magic level +1) with Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (4.89M). Best safe profit: Iksupan (1.90M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (34%) | Light (31%) | 4.89M | 2.04M | 300k | 1.74M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (66%) | Light (48%) | 5.50M | 3.41M | 342k | 3.06M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (71%) | Light (58%) | 5.09M | 3.10M | 446k | 2.65M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (75%) | Light (55%) | 4.75M | 2.36M | 427k | 1.93M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (74%) | Light (71%) | 4.56M | 1.54M | 518k | 1.02M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (69%) | Light (72%) | 3.61M | 2.18M | 463k | 1.72M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (81%) | Light (66%) | 5.30M | 2.66M | 441k | 2.22M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (87%) | Light (60%) | 5.13M | 2.45M | 453k | 1.99M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (153%) | Heavy (102%) | 4.44M | 2.56M | 691k | 1.86M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (113%) | Heavy (87%) | 3.85M | 2.15M | 551k | 1.60M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (117%) | Light (70%) | 3.69M | 2.52M | 510k | 2.01M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (123%) | Light (70%) | 3.58M | 2.13M | 452k | 1.67M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (117%) | Heavy (80%) | 3.57M | 2.19M | 476k | 1.72M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (139%) | Heavy (100%) | 3.47M | 2.27M | 618k | 1.66M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (144%) | Heavy (132%) | 3.47M | 1.98M | 1.12M | 859k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (82%) | Light (49%) | 2.68M | 1.62M | 402k | 1.22M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (116%) | Heavy (78%) | 177k | 107k | 669k | -563k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -340k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Sanguine Rod (600: earth, magic level +4, ice and earth magic level +1) with Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.02M). Best safe profit: Were Lions (2.64M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (31%) | Light (31%) | 5.02M | 2.09M | 294k | 1.80M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (61%) | Light (48%) | 5.80M | 3.59M | 335k | 3.25M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (74%) | Light (64%) | 5.40M | 2.71M | 436k | 2.28M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (65%) | Light (58%) | 5.28M | 3.21M | 444k | 2.77M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (80%) | Light (59%) | 5.20M | 2.48M | 445k | 2.03M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (69%) | Light (53%) | 4.75M | 2.36M | 419k | 1.94M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (68%) | Light (68%) | 4.59M | 1.55M | 509k | 1.04M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (63%) | Light (71%) | 3.68M | 2.23M | 458k | 1.77M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (75%) | Light (48%) | 2.74M | 1.66M | 398k | 1.26M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (141%) | Heavy (100%) | 4.51M | 2.60M | 652k | 1.95M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (104%) | Heavy (85%) | 3.94M | 2.20M | 544k | 1.65M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (108%) | Light (68%) | 3.74M | 2.55M | 502k | 2.05M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (113%) | Light (69%) | 3.63M | 2.15M | 443k | 1.71M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (108%) | Heavy (78%) | 3.62M | 2.22M | 469k | 1.76M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (128%) | Heavy (99%) | 3.55M | 2.33M | 593k | 1.74M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (133%) | Heavy (129%) | 3.52M | 2.01M | 1.07M | 939k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (107%) | Heavy (77%) | 177k | 107k | 662k | -556k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -337k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Sanguine Rod (600: earth, magic level +4, ice and earth magic level +1) with Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.20M). Best safe profit: Were Lions (2.81M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (29%) | Light (30%) | 5.20M | 2.16M | 289k | 1.88M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (56%) | Light (47%) | 5.89M | 3.64M | 324k | 3.32M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (68%) | Light (63%) | 5.53M | 2.77M | 427k | 2.35M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (60%) | Light (56%) | 5.40M | 3.29M | 436k | 2.85M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (73%) | Light (58%) | 5.38M | 2.57M | 442k | 2.12M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (63%) | Light (52%) | 4.88M | 2.42M | 409k | 2.01M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (63%) | Light (67%) | 4.73M | 1.59M | 502k | 1.09M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (58%) | Light (69%) | 3.76M | 2.27M | 448k | 1.83M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (69%) | Light (47%) | 2.81M | 1.70M | 394k | 1.30M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (131%) | Heavy (98%) | 4.65M | 2.68M | 615k | 2.06M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (96%) | Heavy (83%) | 4.03M | 2.25M | 533k | 1.71M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (100%) | Light (68%) | 3.90M | 2.66M | 497k | 2.17M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (105%) | Light (66%) | 3.70M | 2.19M | 434k | 1.76M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (100%) | Light (75%) | 3.67M | 2.26M | 457k | 1.80M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (118%) | Heavy (96%) | 3.62M | 2.37M | 580k | 1.79M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (123%) | Heavy (125%) | 3.62M | 2.07M | 1.02M | 1.04M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (99%) | Light (75%) | 177k | 107k | 654k | -547k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -332k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Sanguine Rod (600: earth, magic level +4, ice and earth magic level +1) with Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.27M). Best safe profit: Were Lions (3.00M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (27%) | Light (29%) | 5.27M | 2.19M | 286k | 1.91M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (52%) | Light (45%) | 5.93M | 3.67M | 316k | 3.35M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (64%) | Light (62%) | 5.64M | 2.83M | 420k | 2.41M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (68%) | Light (57%) | 5.49M | 2.62M | 435k | 2.18M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (55%) | Light (55%) | 5.46M | 3.33M | 430k | 2.89M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (59%) | Light (50%) | 4.90M | 2.43M | 402k | 2.03M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (58%) | Light (65%) | 4.78M | 1.61M | 495k | 1.12M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (54%) | Light (68%) | 3.84M | 2.32M | 443k | 1.87M | 4.7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (64%) | Light (46%) | 2.89M | 1.74M | 390k | 1.35M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (122%) | Heavy (96%) | 4.71M | 2.71M | 574k | 2.14M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (90%) | Heavy (81%) | 4.10M | 2.29M | 526k | 1.76M | 3.5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (93%) | Light (66%) | 3.92M | 2.67M | 489k | 2.18M | 3.4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (93%) | Light (75%) | 3.81M | 2.34M | 457k | 1.89M | 3.5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (97%) | Light (65%) | 3.74M | 2.22M | 426k | 1.79M | 4.8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (114%) | Heavy (124%) | 3.72M | 2.13M | 999k | 1.13M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (110%) | Heavy (94%) | 3.68M | 2.41M | 571k | 1.84M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (92%) | Light (74%) | 177k | 107k | 648k | -541k | 2.4 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; takes 0% of ice damage but 100% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -328k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Moonsilver Spirit Mask (800: magic level +4, physical 3%, energy 8%) instead of the Arboreal Crown, with Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Asura Mirror (5.31M). Best safe profit: Were Lions (3.04M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (26%) | Light (29%) | 5.31M | 2.21M | 282k | 1.93M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (48%) | Light (44%) | 5.93M | 3.67M | 310k | 3.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (59%) | Light (60%) | 5.69M | 2.86M | 414k | 2.44M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (51%) | Light (54%) | 5.56M | 3.39M | 423k | 2.96M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (64%) | Light (55%) | 5.53M | 2.63M | 428k | 2.21M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (213%) | Too heavy (237%) | 6.62M | 3.86M | 2.72M | 1.14M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (193%) | Too heavy (178%) | 6.58M | 4.02M | 1.92M | 2.10M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (243%) | Too heavy (218%) | 6.06M | 3.85M | 2.52M | 1.33M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (372%) | Too heavy (361%) | 5.05M | 2.78M | 4.69M | -1.91M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -400k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (336%) | Too heavy (281%) | 4.84M | 3.85M | 3.45M | 406k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 524k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (328%) | Too heavy (254%) | 3.80M | 2.57M | 3.03M | -457k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -22k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (354%) | Too heavy (308%) | 3.79M | 2.39M | 3.89M | -1.50M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -346k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (229%) | Heavy (143%) | 3.47M | 560k | 1.41M | -851k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -187k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (399%) | Too heavy (364%) | 3.04M | 1.62M | 4.77M | -3.15M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -1.02M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (326%) | Too heavy (299%) | 2.88M | 1.46M | 3.75M | -2.29M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -510k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Moonsilver Spirit Mask (800: magic level +4, physical 3%, energy 8%) instead of the Arboreal Crown, with Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Asura Mirror (5.34M). Best safe profit: Were Lions (3.11M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (24%) | Light (28%) | 5.34M | 2.22M | 277k | 1.95M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (45%) | Light (42%) | 5.93M | 3.67M | 305k | 3.36M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (55%) | Light (59%) | 5.78M | 2.90M | 410k | 2.49M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (48%) | Light (52%) | 5.62M | 3.42M | 416k | 3.01M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (60%) | Light (54%) | 5.60M | 2.67M | 423k | 2.24M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (201%) | Too heavy (232%) | 6.73M | 3.92M | 2.68M | 1.24M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (181%) | Too heavy (175%) | 6.70M | 4.09M | 1.88M | 2.21M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (229%) | Too heavy (215%) | 6.20M | 3.94M | 2.50M | 1.44M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (350%) | Too heavy (356%) | 5.15M | 2.84M | 4.66M | -1.82M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -346k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (316%) | Too heavy (277%) | 4.94M | 3.93M | 3.41M | 517k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 2: 611k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (309%) | Too heavy (250%) | 3.88M | 2.62M | 3.00M | -377k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 30k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (333%) | Too heavy (303%) | 3.86M | 2.44M | 3.85M | -1.41M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -295k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (215%) | Heavy (141%) | 3.54M | 571k | 1.38M | -809k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -177k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (376%) | Too heavy (360%) | 3.11M | 1.66M | 4.75M | -3.10M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -974k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (307%) | Too heavy (294%) | 2.93M | 1.49M | 3.72M | -2.23M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -474k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Moonsilver Spirit Mask (800: magic level +4, physical 3%, energy 8%) instead of the Arboreal Crown, with Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Asura Mirror (5.26M). Best safe profit: Were Lions (3.16M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (52%) | Light (58%) | 5.88M | 2.95M | 406k | 2.54M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (42%) | Light (40%) | 5.77M | 3.57M | 295k | 3.28M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (56%) | Light (54%) | 5.73M | 2.73M | 422k | 2.31M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (45%) | Light (53%) | 5.70M | 3.47M | 419k | 3.05M | 4.9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (48%) | Light (49%) | 5.31M | 2.64M | 400k | 2.24M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (189%) | Too heavy (231%) | 6.93M | 4.04M | 2.70M | 1.34M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (171%) | Too heavy (171%) | 6.77M | 4.14M | 1.86M | 2.28M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (216%) | Too heavy (211%) | 6.27M | 3.98M | 2.47M | 1.51M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (331%) | Too heavy (352%) | 5.27M | 2.90M | 4.65M | -1.75M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -298k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (298%) | Too heavy (273%) | 5.04M | 4.01M | 3.39M | 611k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 692k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (292%) | Too heavy (247%) | 3.95M | 2.67M | 2.98M | -307k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 76k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (315%) | Too heavy (299%) | 3.94M | 2.49M | 3.83M | -1.35M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -250k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (203%) | Heavy (138%) | 3.59M | 580k | 1.35M | -775k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -168k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (355%) | Too heavy (354%) | 3.16M | 1.69M | 4.72M | -3.03M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -937k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (290%) | Too heavy (290%) | 2.98M | 1.51M | 3.68M | -2.17M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -437k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Moonsilver Spirit Mask (800: magic level +4, physical 3%, energy 8%) instead of the Arboreal Crown, with Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Were Hyenas (5.77M). Best safe profit: Were Hyenas (3.28M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (40%) | Light (38%) | 5.77M | 3.57M | 290k | 3.28M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (22%) | Light (26%) | 5.33M | 2.22M | 268k | 1.95M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (49%) | Light (57%) | 5.98M | 3.00M | 400k | 2.60M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (53%) | Light (53%) | 5.89M | 2.81M | 418k | 2.39M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (45%) | Light (48%) | 5.31M | 2.64M | 393k | 2.25M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (179%) | Too heavy (227%) | 7.03M | 4.10M | 2.65M | 1.45M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (162%) | Too heavy (169%) | 6.91M | 4.23M | 1.83M | 2.39M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (204%) | Too heavy (208%) | 6.39M | 4.06M | 2.44M | 1.62M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (313%) | Too heavy (344%) | 5.33M | 2.93M | 4.57M | -1.64M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -251k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (283%) | Too heavy (268%) | 5.12M | 4.07M | 3.35M | 722k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 793k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (276%) | Too heavy (243%) | 4.02M | 2.72M | 2.95M | -226k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 126k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (298%) | Too heavy (294%) | 4.01M | 2.53M | 3.79M | -1.26M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -198k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (192%) | Heavy (136%) | 3.66M | 591k | 1.32M | -734k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -159k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (336%) | Too heavy (348%) | 3.22M | 1.72M | 4.68M | -2.96M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -898k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (275%) | Too heavy (285%) | 3.04M | 1.54M | 3.65M | -2.11M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -395k/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Moonsilver Spirit Mask (800: magic level +4, physical 3%, energy 8%) instead of the Arboreal Crown, with Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Prison -3 (5.89M). Best safe profit: Were Hyenas (3.29M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | Light (49%) | 5.89M | 3.58M | 402k | 3.18M | 4.6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Safe (37%) | Light (37%) | 5.77M | 3.57M | 286k | 3.29M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (46%) | Light (56%) | 6.10M | 3.06M | 395k | 2.67M | 5.1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (50%) | Light (52%) | 5.91M | 2.82M | 412k | 2.40M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (42%) | Light (47%) | 5.45M | 2.71M | 388k | 2.32M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (170%) | Too heavy (223%) | 7.16M | 4.17M | 2.61M | 1.56M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (153%) | Too heavy (166%) | 7.01M | 4.29M | 1.79M | 2.49M | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (194%) | Too heavy (204%) | 6.50M | 4.12M | 2.40M | 1.72M | 6.5 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (298%) | Too heavy (340%) | 5.44M | 3.00M | 4.55M | -1.55M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; most profit one group at a time: -200k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (269%) | Too heavy (265%) | 5.23M | 4.16M | 3.33M | 833k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit with pulls of up to 3: 893k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (262%) | Too heavy (240%) | 4.10M | 2.77M | 2.92M | -146k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: 178k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (283%) | Too heavy (291%) | 4.09M | 2.58M | 3.77M | -1.18M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -150k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (182%) | Heavy (135%) | 3.73M | 602k | 1.30M | -694k | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -149k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (319%) | Too heavy (344%) | 3.28M | 1.75M | 4.65M | -2.90M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 58% of ice damage but 118% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -852k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (261%) | Too heavy (281%) | 3.10M | 1.57M | 3.62M | -2.05M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; takes 65% of ice damage but 113% of earth: an earth preset (exevo fur tera, exori gran tera, stone shower rune) fits better; most profit one group at a time: -355k/h |

No numbers here: Crypt PT, Crypt Solo.

## Instances without numbers
- **Pumin Seal** (from level 400): no spawns for it in the Canary map data.
- **Undead Seal** (from level 400): no spawns for it in the Canary map data.
- **Crypt PT** (from level 800): a party hunt; its monsters are newer than the Canary data this model uses.
- **Crypt Solo** (from level 800): its monsters are newer than the Canary data this model uses.

## Sources
- King Aslan's instance menu (December 2026) for the instances and their suggested minimum levels.
- TibiaWiki: monsters' experience and loot statistics, NPC prices, spells and the 15.25 vocation changes (Forked Glacier, Forked Thorns, stances, staffs).
- Canary (open-source server): spawns, monster attacks and resistances, spell damage formulas.
- tibiamaps.io for the links.
