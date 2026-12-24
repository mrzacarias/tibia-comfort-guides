# King Aslan instanced hunts: monk (December 2026)

King Aslan (an Open Tibia server on client 15.25) has **instanced hunts**: private copies of real hunting places, one menu per level bracket. Nobody shares your respawn there. This guide estimates what a solo monk makes in each one, 50 levels at a time, with the same model as the [public guides](../game_mechanics.md#how-the-numbers-are-made), adapted to a monk and calibrated on tested hunts (see Tested hunts). More tested hunts make the numbers better.

## The short version
- Best raw XP per hour among the instances the typical monk handles safely: 50: none safe; 100: 980k (Stonerefiner); 150: 1.82M (Hero Fortress); 200: 1.92M (Hero Fortress); 250: 2.21M (Iksupan); 300: 2.58M (Iksupan); 400: 2.73M (Iksupan); 500: 5.47M (Asura Mirror); 600: 5.66M (Asura Mirror); 800: 7.49M (Winter Court); 1000: 8.14M (Winter Court).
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

## The numbers in this guide
How the model works: [Game mechanics](../game_mechanics.md#how-the-numbers-are-made). What this guide adds:

- **The instance** is modelled as the real hunting place it copies: its monsters and spawns from the open-source Canary map, linked on tibiamaps.io from each name. King Aslan's copy may hold a different part of it; the Notes name the main monsters, so check them in game.
- **The character** is a typical monk: fist fighting on the public guides' skill path, magic level like a paladin's, the public estimates' monk gear, the Wheel of Destiny's health, the best fist weapon an NPC sells below level 80 and a pair of iron fists (attack 38, physical bond) from 80, no imbuements. Spell damage uses Canary's monk formulas (King Aslan runs on Canary): base power x fist fighting x weapon attack plus level / 5, harmony as Canary counts it, and Thousand Fist Blows (not in Canary) from its TibiaWiki base power. Each harmony point gained or spent heals you a little; the numbers count it.
- **Pulls:** each instance is tried with pulls of 1 (each spawn's own group) up to 8 monsters along the spawn route, with the respawn at Canary's own spawn times (King Aslan runs on Canary; not measured yet). The table shows the pull with the most XP that stays safe; when none is safe, the safest ones (within 10 points of the lowest danger). **Pull** is the average number of monsters per pull you really get.
- **Danger** is how low your health dips in the worst round you meet about once in 1,000 rounds (some 30 minutes of fighting) with 10 monsters (or as many as the spawns let you gather) on you (5 in melee, the rest from range, in the instance's usual mix): each hit rolled the way the server rolls it (most hits land mid-range; a monster's max hit is rare), the round's hits spread over its 2 seconds and your strongest regular heal (`exura gran tio`) cast once a second; potions aren't counted, so they're extra margin. It's a share of your health (half boxes, as the tested hunts: melee in full from at most 5 monsters). **Safe** is up to 40%, **Hard** up to 80%, **Deadly** above.
- **Steady** is the damage you take an hour against your strongest heal spell cast every second (100%: it heals non-stop just to keep up; above that, potions cover the rest). **Light** is up to 75%, **Heavy** up to 150%, **Too heavy** above: even the spell and a potion every second barely keep up.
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

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Nunchaku of Enlightenment (50: attack 33, fist +1, 1 slot; 50k at Enpa-Deia Pema), then Pair of Iron Fists (80: attack 38, 2 slots) or Sai of Enlightenment (100: attack 40, fist +1, 1 slot; 100k at Enpa-Deia Pema); Coned Hat of Enlightenment (70: fist +1; 70k) or Demon Helmet; Legs of Wisdom (80: fist +1, energy 3%) or Zaoan Legs; Yalahari Footwraps (80: fist +2, death 3%) or Badger Boots; Gearwheel Chain (75), Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Nunchaku, Plain Monk Robe or Heat Core, Zaoan Legs, Royal Helmet, Boots of Haste, Harmony Amulet.
- **Impact:** Nunchaku to Pair of Iron Fists is about +21% spell damage at level 80 (fist 76); Sai of Enlightenment is about +29% over the Nunchaku at 100.

No instance is safe for the typical monk at 50; the least dangerous: Cyclop Edron (42% of your health in the worst round).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Hard (57%) | Light (68%) | 515k | 370k | 168k | 203k | 3.5 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Hard (76%) | Heavy (140%) | 450k | 230k | 305k | -75k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19%; most profit with pulls of up to 2: -24k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Hard (42%) | Light (55%) | 305k | 93k | 111k | -18k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (621%) | Too heavy (1244%) | 860k | 532k | 1.55M | -1.02M | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit one group at a time: -734k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Deadly (167%) | Too heavy (242%) | 496k | 0 | 471k | -471k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -297k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Deadly (129%) | Too heavy (330%) | 446k | 235k | 583k | -347k | 4.5 | **more than one potion a second: not huntable like this**; Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; most profit one group at a time: -227k/h |

No numbers here: Gazer Spectre.

## Levels 100–150

**Gear**

- **Free:** a rope, shovel and pick in one item from the [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (from 50, 60+ recommended). Each city branch gives its own tool; Carlin's is the Squeezing Gear of Girlpower: start with [Emma, above the Carlin prison](https://tibiamaps.io/map#32384,31781,6:2). Only one branch per character. The last mission is the hard one: go with a team, or buy the Technomancer Beard from Black Bert (needs [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). On the way: a Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, the Mad Technomancer, demon skeletons and a wyvern.
- **Realistic:** Nunchaku of Enlightenment (50: attack 33, fist +1, 1 slot; 50k at Enpa-Deia Pema), then Pair of Iron Fists (80: attack 38, 2 slots) or Sai of Enlightenment (100: attack 40, fist +1, 1 slot; 100k at Enpa-Deia Pema); Coned Hat of Enlightenment (70: fist +1; 70k) or Demon Helmet; Legs of Wisdom (80: fist +1, energy 3%) or Zaoan Legs; Yalahari Footwraps (80: fist +2, death 3%) or Badger Boots; Gearwheel Chain (75), Butterfly Ring. Stealth Rings for Corym Mines.
- **Cheap:** Nunchaku, Plain Monk Robe or Heat Core, Zaoan Legs, Royal Helmet, Boots of Haste, Harmony Amulet.
- **Impact:** Nunchaku to Pair of Iron Fists is about +21% spell damage at level 80 (fist 76); Sai of Enlightenment is about +29% over the Nunchaku at 100.

Best safe XP: Stonerefiner (980k). Best safe profit: Stonerefiner (533k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (21%) | Light (12%) | 980k | 704k | 171k | 533k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (27%) | Light (25%) | 924k | 473k | 208k | 265k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (17%) | Light (8%) | 489k | 149k | 137k | 12k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (74%) | Light (70%) | 1.65M | 0 | 594k | -594k | 2.0 | **more than one potion a second: not huntable like this**; Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -79k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Hard (57%) | Light (64%) | 1.63M | 860k | 410k | 450k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Deadly (313%) | Too heavy (292%) | 2.68M | 1.66M | 1.25M | 411k | 5.6 | **more than one potion a second: not huntable like this**; Werehyaena 72%, Werehyaena Shaman 28%; most profit with pulls of up to 4: 440k/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Deadly (242%) | Heavy (143%) | 7k | 4k | 908k | -904k | 1.1 | **more than one potion a second: not huntable like this**; Gazer Spectre 100%; takes 15% of physical damage but 100% of earth: an earth-bond weapon fits better |

## Levels 150–200

**Gear**

- **Realistic:** Umbral Katar (120: attack 40, fist +2, 1 slot), Depth Claws (135: fist +2, 2 slots) or Bambus Jo (150: fist +2, 2 slots); Gnomish Cuirass (150: fist +3, physical 2%) or Robe of Enlightenment (150: fist +3, magic level +1, ice 4%; 150k at Enpa-Deia Pema); Jade Conical Hat (110: fist +2, ice 4%), then Dark Vision Bandana (180: fist +2, 2 slots); Jungle Survivor Legs (130: fist +1, fire 4%); Gnomish Footwraps (150: fist +2, physical 2%); Foxtail Amulet (100: physical 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), The Curse Spreads mission), Butterfly Ring.
- **Cheap:** keep your 50–120 gear: Sai of Enlightenment or Pair of Iron Fists, Coned Hat of Enlightenment, Legs of Wisdom, Yalahari Footwraps, Gearwheel Chain, Butterfly Ring.
- **Impact:** the hunting place matters more than gear here. Sai of Enlightenment to Bambus Jo is only about +1% spell damage at level 150 (fist 89); a fist +3 armor adds about +3%.

Best safe XP: Hero Fortress (1.82M). Best safe profit: Hero Fortress (612k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (32%) | Light (48%) | 1.82M | 960k | 350k | 610k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (28%) | Light (40%) | 1.41M | 687k | 306k | 381k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (13%) | Light (8%) | 1.00M | 719k | 183k | 536k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (16%) | Light (18%) | 945k | 484k | 179k | 305k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (11%) | Light (6%) | 528k | 161k | 133k | 28k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Hard (44%) | Light (55%) | 1.65M | 0 | 460k | -460k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -36k/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (149%) | Heavy (132%) | 2.29M | 1.74M | 706k | 1.03M | 3.9 | **more than one potion a second: not huntable like this**; Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (239%) | Too heavy (225%) | 1.33M | 719k | 1.15M | -430k | 3.5 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better; most profit one group at a time: -319k/h |

No numbers here: Burster Spectre.

## Levels 200–250

**Gear**

- **Realistic:** Cobra Bo (250: attack 42, fist +4, 2 slots) or Lion Claws (270: attack 43, fist +4); Stoic Iks Robe (250: fist +4, physical 2%, energy 5%, 2 slots) or an elemental robe (200: fist +4, +8% against one element, −8% against another); Norcferatu Bonehood (230: fist +2, physical 2%, ice 5%, 2 slots); Norcferatu Fleshguards (230: fist +2, death 4%); Iks Footwraps (250: fist +2, fire 4%); Foxtail Amulet, Butterfly Ring.
- **Cheap:** Umbral Katar or Depth Claws, Robe of Enlightenment, Dark Vision Bandana, Jungle Survivor Legs, Gnomish Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** Bambus Jo to Lion Claws is about +10% spell damage at level 250 (fist 98); Cobra Bo about +7%.

Best safe XP: Hero Fortress (1.92M). Best safe profit: Hero Fortress (720k).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (21%) | Light (38%) | 1.92M | 1.01M | 293k | 720k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (31%) | Light (46%) | 1.85M | 0 | 414k | -414k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: -7k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (18%) | Light (31%) | 1.47M | 716k | 258k | 458k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (10%) | Light (6%) | 981k | 705k | 180k | 525k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (12%) | Light (14%) | 967k | 495k | 168k | 327k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Safe (8%) | Light (4%) | 518k | 158k | 123k | 35k | 3.3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Deadly (109%) | Heavy (108%) | 2.50M | 1.90M | 604k | 1.29M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Deadly (178%) | Too heavy (191%) | 1.53M | 824k | 1.06M | -236k | 3.5 | **more than one potion a second: not huntable like this**; Ripper Spectre 59%, Arachnophobica 41%; takes 64% of physical damage but 90% of earth: an earth-bond weapon fits better; most profit with pulls of up to 3: -162k/h |

No numbers here: Burster Spectre.

## Levels 250–300

**Gear**

- **Realistic:** Cobra Bo (250: attack 42, fist +4, 2 slots) or Lion Claws (270: attack 43, fist +4); Stoic Iks Robe (250: fist +4, physical 2%, energy 5%, 2 slots) or an elemental robe (200: fist +4, +8% against one element, −8% against another); Norcferatu Bonehood (230: fist +2, physical 2%, ice 5%, 2 slots); Norcferatu Fleshguards (230: fist +2, death 4%); Iks Footwraps (250: fist +2, fire 4%); Foxtail Amulet, Butterfly Ring.
- **Cheap:** Umbral Katar or Depth Claws, Robe of Enlightenment, Dark Vision Bandana, Jungle Survivor Legs, Gnomish Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** Bambus Jo to Lion Claws is about +10% spell damage at level 250 (fist 98); Cobra Bo about +7%.

Best safe XP: Iksupan (2.21M). Best safe profit: Iksupan (1.36M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (36%) | Light (44%) | 2.21M | 1.73M | 367k | 1.36M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (16%) | Light (38%) | 2.21M | 1.16M | 297k | 866k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (15%) | Light (29%) | 1.57M | 766k | 241k | 524k | 2.6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (8%) | Light (6%) | 1.08M | 773k | 197k | 576k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (10%) | Light (13%) | 1.04M | 535k | 176k | 360k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Safe (24%) | Light (57%) | 958k | 0 | 190k | -190k | 2.0 | Ravenous Lava Lurker 100%; drops almost nothing (TibiaWiki loot statistics); most profit one group at a time: 0/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (73%) | Heavy (115%) | 4.05M | 1.69M | 659k | 1.03M | 4.1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (73%) | Heavy (143%) | 2.85M | 1.85M | 819k | 1.03M | 2.9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (71%) | Heavy (101%) | 2.76M | 1.76M | 662k | 1.10M | 1.7 | Fury 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (122%) | Too heavy (290%) | 4.66M | 2.31M | 1.51M | 803k | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 3: 868k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (223%) | Too heavy (491%) | 4.62M | 1.85M | 2.79M | -942k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -795k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (129%) | Too heavy (209%) | 3.93M | 1.95M | 1.14M | 815k | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (131%) | Too heavy (264%) | 3.87M | 1.31M | 1.45M | -146k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit with pulls of up to 2: -77k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (117%) | Too heavy (223%) | 3.80M | 2.31M | 1.25M | 1.06M | 3.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (127%) | Too heavy (256%) | 3.02M | 1.45M | 1.44M | 7k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit with pulls of up to 2: 37k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Deadly (87%) | Too heavy (171%) | 2.85M | 1.71M | 1.05M | 657k | 3.1 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (150%) | Too heavy (297%) | 2.77M | 1.24M | 1.74M | -498k | 3.1 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -261k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (223%) | Too heavy (386%) | 2.30M | 1.16M | 2.12M | -960k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -576k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (108%) | Too heavy (250%) | 297k | 148k | 1.42M | -1.27M | 2.7 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; takes 35% of physical damage but 96% of earth: an earth-bond weapon fits better |

## Levels 300–350

**Gear**

- **Realistic:** Falcon Sai (300: attack 43, fist +4, 2 slots) or Amber Kusarigama (330: attack 44, fist +4, magic level +1); Merudri Battle Mail (300: fist +4, magic level +1, earth 10%) or Stag Robe (350: fist +4, physical 4%); Demon Mengu (300: fist +2, magic level +1, physical 2%, death 6%); Mutant Hide Trousers (300: fist +2, magic level +1, physical 2%, earth 5%); Stag Footwraps (350: fist +2, physical 2%, death 3%); Foxtail Amulet, Butterfly Ring.
- **Cheap:** Lion Claws (as strong as Falcon Sai), Stoic Iks Robe, Norcferatu Bonehood, Norcferatu Fleshguards, Iks Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** Lion Claws to Amber Kusarigama is only about +2% at level 350 (fist 102); Powerful Punch (+4 fist) gives about +4%, so spend on imbuements first.

Best safe XP: Iksupan (2.58M). Best safe profit: Iksupan (1.56M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (30%) | Light (49%) | 2.58M | 2.01M | 448k | 1.56M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (13%) | Light (41%) | 2.50M | 1.32M | 348k | 970k | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (20%) | Light (36%) | 1.74M | 768k | 266k | 502k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (7%) | Light (6%) | 1.19M | 854k | 242k | 611k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (8%) | Light (14%) | 1.13M | 579k | 211k | 368k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (61%) | Heavy (131%) | 4.84M | 2.02M | 786k | 1.23M | 4.1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (72%) | Too heavy (203%) | 3.55M | 2.13M | 1.27M | 858k | 3.1 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (72%) | Heavy (128%) | 3.51M | 2.67M | 748k | 1.92M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (60%) | Too heavy (169%) | 3.51M | 2.28M | 1.02M | 1.26M | 2.9 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (59%) | Heavy (119%) | 3.39M | 2.17M | 831k | 1.33M | 1.7 | Fury 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (101%) | Too heavy (336%) | 5.72M | 2.83M | 1.79M | 1.04M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.10M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (186%) | Too heavy (568%) | 5.67M | 2.26M | 3.34M | -1.08M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -917k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (109%) | Too heavy (318%) | 4.87M | 1.64M | 1.81M | -163k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit with pulls of up to 2: -84k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (107%) | Too heavy (246%) | 4.84M | 2.40M | 1.37M | 1.03M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (97%) | Too heavy (298%) | 4.72M | 2.88M | 1.75M | 1.13M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.37M/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (105%) | Too heavy (309%) | 3.81M | 1.83M | 1.80M | 26k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; most profit with pulls of up to 2: 60k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (124%) | Too heavy (358%) | 3.52M | 1.58M | 2.17M | -596k | 3.1 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit one group at a time: -317k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (186%) | Too heavy (466%) | 2.90M | 1.46M | 2.65M | -1.19M | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -716k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Deadly (90%) | Too heavy (316%) | 371k | 183k | 1.85M | -1.67M | 2.8 | **more than one potion a second: not huntable like this**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better |

## Levels 350–400

**Gear**

- **Realistic:** Falcon Sai (300: attack 43, fist +4, 2 slots) or Amber Kusarigama (330: attack 44, fist +4, magic level +1); Merudri Battle Mail (300: fist +4, magic level +1, earth 10%) or Stag Robe (350: fist +4, physical 4%); Demon Mengu (300: fist +2, magic level +1, physical 2%, death 6%); Mutant Hide Trousers (300: fist +2, magic level +1, physical 2%, earth 5%); Stag Footwraps (350: fist +2, physical 2%, death 3%); Foxtail Amulet, Butterfly Ring.
- **Cheap:** Lion Claws (as strong as Falcon Sai), Stoic Iks Robe, Norcferatu Bonehood, Norcferatu Fleshguards, Iks Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** Lion Claws to Amber Kusarigama is only about +2% at level 350 (fist 102); Powerful Punch (+4 fist) gives about +4%, so spend on imbuements first.

Best safe XP: Iksupan (2.61M). Best safe profit: Iksupan (1.61M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Safe (25%) | Light (46%) | 2.61M | 2.03M | 427k | 1.61M | 2.9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Safe (11%) | Light (37%) | 2.54M | 1.34M | 327k | 1.01M | 4.6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Safe (16%) | Light (32%) | 1.76M | 774k | 252k | 521k | 4.2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Safe (6%) | Light (5%) | 1.19M | 854k | 242k | 611k | 3.3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Safe (7%) | Light (12%) | 1.13M | 579k | 211k | 368k | 3.9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (52%) | Heavy (127%) | 5.09M | 2.12M | 742k | 1.38M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Hard (51%) | Too heavy (160%) | 3.71M | 2.41M | 957k | 1.46M | 2.9 | **more than one potion a second: not huntable like this**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (61%) | Too heavy (190%) | 3.69M | 2.21M | 1.15M | 1.06M | 3.1 | **more than one potion a second: not huntable like this**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Hard (61%) | Heavy (120%) | 3.65M | 2.77M | 691k | 2.08M | 3.9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Hard (50%) | Heavy (108%) | 3.39M | 2.17M | 773k | 1.39M | 1.7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Hard (77%) | Too heavy (328%) | 406k | 202k | 2.43M | -2.23M | 2.4 | **more than one potion a second: not huntable like this**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; takes 34% of physical damage but 96% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.98M/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Deadly (87%) | Too heavy (319%) | 6.00M | 2.97M | 1.68M | 1.29M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.35M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Deadly (159%) | Too heavy (536%) | 5.90M | 2.36M | 3.21M | -849k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit one group at a time: -717k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Deadly (93%) | Too heavy (299%) | 5.09M | 1.72M | 1.69M | 31k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit with pulls of up to 2: 95k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Deadly (92%) | Too heavy (229%) | 4.98M | 2.47M | 1.24M | 1.23M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Deadly (83%) | Too heavy (279%) | 4.91M | 2.99M | 1.61M | 1.38M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.61M/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Deadly (90%) | Too heavy (292%) | 4.00M | 1.92M | 1.68M | 235k | 2.9 | **more than one potion a second: not huntable like this**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Deadly (106%) | Too heavy (338%) | 3.68M | 1.65M | 2.06M | -405k | 3.1 | **more than one potion a second: not huntable like this**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; most profit with pulls of up to 2: -164k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Deadly (159%) | Too heavy (440%) | 3.03M | 1.53M | 2.53M | -994k | 3.1 | **more than one potion a second: not huntable like this**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; takes 48% of physical damage but 80% of earth: an earth-bond weapon fits better; most profit one group at a time: -574k/h |

## Levels 400–450

**Gear**

- **Realistic:** Soulkamas (400: attack 44, fist +4, magic level +1, 3 slots), then Crypt Strike (450: attack 45, 3 slots); Soulgarb (400: fist +4, magic level +2, physical 4%, ice 8%), Ethereal Coned Hat (400: fist +3, magic level +2, physical 4%, fire 8%), Sanguine Trousers (500: fist +4, magic level +2, physical 4%, energy 8%), Soulsoles (400: fist +3, speed +20, physical 3%, ice 6%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every fist point and protection on top is extra. A 3-slot weapon fits Void, Vampirism and Punch.

Best safe XP: Iksupan (2.73M). Best safe profit: Iksupan (1.73M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (75%) | Too heavy (298%) | 6.13M | 3.03M | 1.57M | 1.47M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.49M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Hard (45%) | Heavy (119%) | 5.20M | 2.17M | 695k | 1.47M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (80%) | Too heavy (216%) | 5.14M | 2.55M | 1.15M | 1.40M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (72%) | Too heavy (263%) | 5.07M | 3.08M | 1.51M | 1.58M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 1.80M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (76%) | Too heavy (314%) | 4.79M | 2.89M | 1.75M | 1.15M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14%; most profit with pulls of up to 3: 1.17M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Hard (74%) | Too heavy (185%) | 4.50M | 2.78M | 858k | 1.93M | 5.6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (116%) | Too heavy (352%) | 6.40M | 3.80M | 2.09M | 1.70M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; most profit with pulls of up to 4: 1.74M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (140%) | Too heavy (430%) | 5.37M | 3.09M | 2.44M | 656k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 691k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (93%) | Too heavy (267%) | 5.29M | 2.52M | 1.53M | 990k | 4.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Deadly (83%) | Too heavy (282%) | 5.22M | 2.62M | 1.61M | 1.01M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.09M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (109%) | Too heavy (354%) | 4.58M | 2.56M | 2.01M | 548k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 634k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Deadly (81%) | Too heavy (205%) | 4.12M | 2.49M | 1.19M | 1.30M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (114%) | Too heavy (338%) | 4.02M | 2.48M | 1.91M | 570k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 637k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (137%) | Too heavy (581%) | 3.94M | 2.25M | 3.44M | -1.19M | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -564k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (129%) | Too heavy (414%) | 3.85M | 2.52M | 2.38M | 140k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 321k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (112%) | Too heavy (295%) | 3.77M | 2.57M | 1.78M | 787k | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 909k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (106%) | Too heavy (254%) | 3.70M | 2.23M | 1.44M | 788k | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realistic:** Soulkamas (400: attack 44, fist +4, magic level +1, 3 slots), then Crypt Strike (450: attack 45, 3 slots); Soulgarb (400: fist +4, magic level +2, physical 4%, ice 8%), Ethereal Coned Hat (400: fist +3, magic level +2, physical 4%, fire 8%), Sanguine Trousers (500: fist +4, magic level +2, physical 4%, energy 8%), Soulsoles (400: fist +3, speed +20, physical 3%, ice 6%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every fist point and protection on top is extra. A 3-slot weapon fits Void, Vampirism and Punch.

Best safe XP: Asura Mirror (5.29M). Best safe profit: Iksupan (1.75M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (39%) | Heavy (111%) | 5.29M | 2.20M | 652k | 1.55M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (67%) | Too heavy (284%) | 6.36M | 3.15M | 1.46M | 1.68M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.71M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (72%) | Too heavy (270%) | 5.45M | 1.84M | 1.48M | 355k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit with pulls of up to 3: 405k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (74%) | Too heavy (269%) | 5.40M | 2.71M | 1.51M | 1.20M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.28M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (71%) | Too heavy (203%) | 5.26M | 2.61M | 1.04M | 1.57M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (64%) | Too heavy (250%) | 5.24M | 3.19M | 1.39M | 1.80M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.01M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (67%) | Too heavy (299%) | 4.96M | 3.00M | 1.65M | 1.35M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (72%) | Too heavy (198%) | 4.32M | 2.61M | 1.11M | 1.49M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (103%) | Too heavy (335%) | 6.63M | 3.93M | 1.99M | 1.94M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; most profit with pulls of up to 4: 1.98M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (125%) | Too heavy (408%) | 5.54M | 3.19M | 2.32M | 870k | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 903k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Deadly (82%) | Too heavy (254%) | 5.46M | 2.60M | 1.43M | 1.17M | 4.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (96%) | Too heavy (338%) | 4.75M | 2.65M | 1.91M | 742k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 828k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (101%) | Too heavy (320%) | 4.14M | 2.55M | 1.79M | 757k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 821k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (121%) | Too heavy (554%) | 4.11M | 2.35M | 3.32M | -976k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -418k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (115%) | Too heavy (396%) | 4.00M | 2.62M | 2.28M | 337k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 513k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (99%) | Too heavy (282%) | 3.92M | 2.67M | 1.69M | 988k | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.11M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (94%) | Too heavy (242%) | 3.84M | 2.31M | 1.35M | 967k | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realistic:** Soulkamas (400: attack 44, fist +4, magic level +1, 3 slots), then Crypt Strike (450: attack 45, 3 slots); Soulgarb (400: fist +4, magic level +2, physical 4%, ice 8%), Ethereal Coned Hat (400: fist +3, magic level +2, physical 4%, fire 8%), Sanguine Trousers (500: fist +4, magic level +2, physical 4%, energy 8%), Soulsoles (400: fist +3, speed +20, physical 3%, ice 6%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every fist point and protection on top is extra. A 3-slot weapon fits Void, Vampirism and Punch.

Best safe XP: Asura Mirror (5.47M). Best safe profit: Roshamuul (1.84M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (35%) | Heavy (106%) | 5.47M | 2.28M | 617k | 1.66M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (60%) | Too heavy (270%) | 6.54M | 3.24M | 1.35M | 1.89M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (74%) | Too heavy (243%) | 5.64M | 2.69M | 1.33M | 1.36M | 4.2 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (64%) | Too heavy (255%) | 5.61M | 1.89M | 1.37M | 522k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit with pulls of up to 3: 570k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (66%) | Too heavy (255%) | 5.57M | 2.79M | 1.40M | 1.39M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.47M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (63%) | Too heavy (196%) | 5.49M | 2.73M | 984k | 1.74M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (57%) | Too heavy (237%) | 5.40M | 3.29M | 1.28M | 2.01M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.18M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (60%) | Too heavy (284%) | 5.12M | 3.09M | 1.54M | 1.55M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (65%) | Too heavy (189%) | 4.47M | 2.70M | 1.06M | 1.64M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (92%) | Too heavy (319%) | 6.84M | 4.06M | 1.87M | 2.18M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; most profit with pulls of up to 4: 2.22M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (112%) | Too heavy (395%) | 5.83M | 3.36M | 2.25M | 1.10M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 1.13M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Deadly (86%) | Too heavy (322%) | 4.90M | 2.74M | 1.80M | 933k | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 1.02M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (109%) | Too heavy (529%) | 4.28M | 2.45M | 3.21M | -765k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -268k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (91%) | Too heavy (304%) | 4.28M | 2.63M | 1.69M | 946k | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 1.01M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (103%) | Too heavy (375%) | 4.10M | 2.69M | 2.16M | 529k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 696k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (89%) | Too heavy (269%) | 4.05M | 2.76M | 1.58M | 1.18M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.31M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Deadly (84%) | Too heavy (233%) | 4.01M | 2.42M | 1.26M | 1.16M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

No numbers here: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realistic:** Soulkamas (400: attack 44, fist +4, magic level +1, 3 slots), then Crypt Strike (450: attack 45, 3 slots); Soulgarb (400: fist +4, magic level +2, physical 4%, ice 8%), Ethereal Coned Hat (400: fist +3, magic level +2, physical 4%, fire 8%), Sanguine Trousers (500: fist +4, magic level +2, physical 4%, energy 8%), Soulsoles (400: fist +3, speed +20, physical 3%, ice 6%). Guardian gems in the Wheel (resistances).
- **Cheap:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impact:** the numbers here assume the 200 band's armor, so every fist point and protection on top is extra. A 3-slot weapon fits Void, Vampirism and Punch.

Best safe XP: Asura Mirror (5.56M). Best safe profit: Were Lions (2.48M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (32%) | Heavy (100%) | 5.56M | 2.32M | 578k | 1.74M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (54%) | Too heavy (256%) | 6.70M | 3.32M | 1.24M | 2.08M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (58%) | Too heavy (246%) | 5.84M | 1.97M | 1.28M | 692k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44%; most profit with pulls of up to 3: 735k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (67%) | Too heavy (237%) | 5.83M | 2.78M | 1.29M | 1.49M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit with pulls of up to 6: 1.55M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (60%) | Too heavy (244%) | 5.75M | 2.88M | 1.30M | 1.59M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.65M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (57%) | Too heavy (185%) | 5.60M | 2.78M | 927k | 1.85M | 3.5 | **more than one potion a second: not huntable like this**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (52%) | Too heavy (227%) | 5.60M | 3.41M | 1.18M | 2.23M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.35M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (55%) | Too heavy (273%) | 5.31M | 3.21M | 1.45M | 1.75M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (78%) | Too heavy (309%) | 5.07M | 2.83M | 1.70M | 1.12M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 1.21M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (58%) | Too heavy (181%) | 4.64M | 2.80M | 1.02M | 1.78M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (76%) | Too heavy (223%) | 4.15M | 2.50M | 1.17M | 1.34M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Deadly (84%) | Too heavy (302%) | 7.01M | 4.16M | 1.75M | 2.40M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; most profit with pulls of up to 4: 2.43M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (101%) | Too heavy (378%) | 6.01M | 3.46M | 2.15M | 1.32M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 1.34M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (99%) | Too heavy (510%) | 4.48M | 2.56M | 3.12M | -563k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: -122k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Deadly (82%) | Too heavy (292%) | 4.44M | 2.73M | 1.59M | 1.14M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 1.20M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (93%) | Too heavy (361%) | 4.25M | 2.79M | 2.06M | 723k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 884k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Deadly (81%) | Too heavy (256%) | 4.17M | 2.84M | 1.47M | 1.38M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.50M/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Sanguine Claws (600: attack 45, fist +4, magic level +2) with Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.66M). Best safe profit: Were Lions (2.56M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (29%) | Heavy (94%) | 5.66M | 2.36M | 548k | 1.81M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (76%) | Too heavy (289%) | 7.21M | 4.28M | 1.65M | 2.63M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (49%) | Too heavy (242%) | 6.83M | 3.38M | 1.12M | 2.26M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (53%) | Too heavy (236%) | 6.03M | 2.03M | 1.18M | 856k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (61%) | Too heavy (226%) | 5.96M | 2.84M | 1.18M | 1.66M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit with pulls of up to 6: 1.72M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (54%) | Too heavy (232%) | 5.89M | 2.96M | 1.19M | 1.76M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.82M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (52%) | Too heavy (176%) | 5.75M | 2.85M | 882k | 1.97M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (47%) | Too heavy (214%) | 5.67M | 3.45M | 1.07M | 2.38M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.46M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (50%) | Too heavy (260%) | 5.44M | 3.29M | 1.35M | 1.94M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (72%) | Too heavy (296%) | 5.21M | 2.91M | 1.60M | 1.31M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 1.39M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (53%) | Too heavy (173%) | 4.79M | 2.89M | 980k | 1.91M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (75%) | Too heavy (278%) | 4.55M | 2.80M | 1.49M | 1.31M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 1.37M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (70%) | Too heavy (215%) | 4.32M | 2.60M | 1.12M | 1.48M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (74%) | Too heavy (246%) | 4.31M | 2.94M | 1.37M | 1.57M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.69M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (93%) | Too heavy (362%) | 6.21M | 3.57M | 2.05M | 1.53M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 1.55M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (90%) | Too heavy (487%) | 4.63M | 2.64M | 3.00M | -358k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 23k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Deadly (85%) | Too heavy (346%) | 4.38M | 2.87M | 1.96M | 911k | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 1.07M/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Sanguine Claws (600: attack 45, fist +4, magic level +2) with Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Asura Mirror (5.77M). Best safe profit: Were Lions (2.63M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Safe (26%) | Heavy (90%) | 5.77M | 2.40M | 514k | 1.89M | 4.3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (70%) | Too heavy (275%) | 7.38M | 4.38M | 1.53M | 2.84M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (45%) | Too heavy (231%) | 7.02M | 3.48M | 1.02M | 2.46M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (56%) | Too heavy (218%) | 6.16M | 2.94M | 1.09M | 1.85M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; most profit with pulls of up to 6: 1.87M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (49%) | Too heavy (224%) | 6.16M | 2.08M | 1.09M | 985k | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (50%) | Too heavy (222%) | 6.05M | 3.04M | 1.09M | 1.95M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better; most profit with pulls of up to 6: 1.98M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (48%) | Too heavy (171%) | 6.01M | 2.98M | 848k | 2.13M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Hard (43%) | Too heavy (205%) | 5.86M | 3.57M | 1.02M | 2.55M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.61M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (46%) | Too heavy (249%) | 5.61M | 3.39M | 1.25M | 2.14M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (66%) | Too heavy (282%) | 5.33M | 2.97M | 1.49M | 1.49M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 1.57M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (49%) | Too heavy (167%) | 4.97M | 3.00M | 949k | 2.05M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (69%) | Too heavy (268%) | 4.71M | 2.90M | 1.39M | 1.51M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 1.56M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (79%) | Too heavy (330%) | 4.48M | 2.94M | 1.84M | 1.09M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 1.24M/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (68%) | Too heavy (236%) | 4.45M | 3.04M | 1.28M | 1.76M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 4: 1.85M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (64%) | Too heavy (206%) | 4.44M | 2.68M | 1.08M | 1.60M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Deadly (85%) | Too heavy (347%) | 6.40M | 3.69M | 1.95M | 1.74M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 1.76M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Deadly (83%) | Too heavy (469%) | 4.80M | 2.74M | 2.90M | -155k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 169k/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Sanguine Claws (600: attack 45, fist +4, magic level +2) with Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Prison -3 (6.02M). Best safe profit: Prison -3 (2.73M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (40%) | Too heavy (200%) | 6.02M | 3.67M | 985k | 2.68M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.73M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (65%) | Too heavy (268%) | 7.57M | 4.49M | 1.44M | 3.05M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Hard (42%) | Too heavy (224%) | 7.16M | 3.55M | 957k | 2.59M | 5.6 | **more than one potion a second: not huntable like this**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (78%) | Too heavy (385%) | 7.16M | 2.86M | 2.39M | 473k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 558k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (79%) | Too heavy (339%) | 6.59M | 3.80M | 1.86M | 1.94M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 1.96M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (45%) | Too heavy (220%) | 6.38M | 2.15M | 1.05M | 1.10M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (52%) | Too heavy (213%) | 6.34M | 3.02M | 1.05M | 1.97M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (46%) | Too heavy (216%) | 6.21M | 3.12M | 1.01M | 2.11M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (44%) | Too heavy (163%) | 6.03M | 2.99M | 807k | 2.19M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Hard (42%) | Too heavy (244%) | 5.78M | 3.49M | 1.17M | 2.32M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (61%) | Too heavy (277%) | 5.51M | 3.07M | 1.41M | 1.66M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 1.75M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (45%) | Too heavy (164%) | 5.13M | 3.10M | 922k | 2.17M | 2.5 | **more than one potion a second: not huntable like this**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (77%) | Too heavy (458%) | 4.96M | 2.83M | 2.80M | 33k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 302k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (64%) | Too heavy (259%) | 4.81M | 2.96M | 1.30M | 1.66M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 1.72M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (73%) | Too heavy (322%) | 4.61M | 3.02M | 1.75M | 1.27M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 1.41M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (59%) | Too heavy (203%) | 4.61M | 2.78M | 1.05M | 1.73M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (63%) | Too heavy (231%) | 4.58M | 3.13M | 1.19M | 1.94M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better; most profit with pulls of up to 6: 1.99M/h |

No numbers here: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Sanguine Claws (600: attack 45, fist +4, magic level +2) with Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles and guardian gems, and Forge tiers (each tier adds onslaught, ruse or momentum).

Best safe XP: Winter Court (7.35M). Best safe profit: Prison -3 (2.87M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (39%) | Too heavy (215%) | 7.35M | 3.64M | 914k | 2.72M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Safe (37%) | Too heavy (190%) | 6.15M | 3.74M | 941k | 2.80M | 4.6 | **more than one potion a second: not huntable like this**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; most profit with pulls of up to 3: 2.87M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Safe (39%) | Too heavy (233%) | 5.90M | 3.57M | 1.07M | 2.50M | 4.7 | **more than one potion a second: not huntable like this**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (61%) | Too heavy (256%) | 7.74M | 4.59M | 1.33M | 3.26M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (73%) | Too heavy (355%) | 7.26M | 2.90M | 2.17M | 734k | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (74%) | Too heavy (328%) | 6.81M | 3.92M | 1.77M | 2.15M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; most profit with pulls of up to 4: 2.17M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Hard (42%) | Too heavy (210%) | 6.53M | 2.20M | 1.01M | 1.19M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Hard (48%) | Too heavy (203%) | 6.46M | 3.08M | 1.00M | 2.08M | 4.4 | **more than one potion a second: not huntable like this**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Hard (43%) | Too heavy (206%) | 6.35M | 3.19M | 960k | 2.22M | 5.1 | **more than one potion a second: not huntable like this**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; takes 95% of physical damage but 110% of earth: an earth-bond weapon fits better |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Hard (41%) | Too heavy (156%) | 6.20M | 3.08M | 772k | 2.30M | 3.5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Hard (57%) | Too heavy (264%) | 5.62M | 3.14M | 1.30M | 1.84M | 3.5 | **more than one potion a second: not huntable like this**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; most profit with pulls of up to 4: 1.92M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Hard (42%) | Too heavy (158%) | 5.30M | 3.20M | 896k | 2.31M | 2.5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Hard (72%) | Too heavy (442%) | 5.14M | 2.94M | 2.70M | 232k | 3.8 | **more than one potion a second: not huntable like this**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; takes 84% of physical damage but 104% of energy: an energy-bond weapon fits better; most profit one group at a time: 448k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Hard (60%) | Too heavy (251%) | 4.99M | 3.07M | 1.21M | 1.86M | 3.5 | **more than one potion a second: not huntable like this**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; most profit with pulls of up to 4: 1.91M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Hard (55%) | Too heavy (195%) | 4.75M | 2.86M | 1.02M | 1.85M | 2.3 | **more than one potion a second: not huntable like this**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Hard (68%) | Too heavy (308%) | 4.71M | 3.09M | 1.64M | 1.45M | 3.6 | **more than one potion a second: not huntable like this**; Rhindeer 35%, Crape Man 33%, Harpy 23%; most profit with pulls of up to 3: 1.58M/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Hard (58%) | Too heavy (220%) | 4.68M | 3.19M | 1.09M | 2.10M | 3.4 | **more than one potion a second: not huntable like this**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; takes 80% of physical damage but 100% of earth: an earth-bond weapon fits better |

No numbers here: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, physical 5%, earth 8%) instead of the Ethereal Coned Hat, with Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (7.49M). Best safe profit: Prison -3 (2.98M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (36%) | Too heavy (205%) | 7.49M | 3.71M | 869k | 2.84M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (39%) | Too heavy (204%) | 6.75M | 2.28M | 975k | 1.30M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (57%) | Too heavy (246%) | 7.91M | 4.69M | 1.22M | 3.47M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (68%) | Too heavy (352%) | 7.46M | 2.98M | 2.15M | 824k | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 907k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (69%) | Too heavy (316%) | 7.02M | 4.04M | 1.67M | 2.37M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (115%) | Too heavy (734%) | 8.24M | 5.03M | 5.03M | 155 | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.20M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (216%) | Too heavy (1225%) | 7.62M | 4.06M | 8.56M | -4.50M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.53M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (179%) | Too heavy (915%) | 7.28M | 4.92M | 6.38M | -1.46M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit one group at a time: -295k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (193%) | Too heavy (1033%) | 7.26M | 4.58M | 7.01M | -2.43M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -681k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (177%) | Too heavy (1007%) | 7.08M | 3.59M | 6.85M | -3.26M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -868k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (118%) | Too heavy (901%) | 7.02M | 4.09M | 6.18M | -2.08M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -409k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (146%) | Too heavy (763%) | 6.99M | 4.44M | 5.28M | -846k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -523k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (197%) | Too heavy (1047%) | 6.62M | 5.27M | 7.32M | -2.06M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -653k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (124%) | Too heavy (484%) | 6.56M | 1.06M | 3.06M | -2.00M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -633k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (214%) | Too heavy (1307%) | 4.59M | 2.53M | 9.06M | -6.53M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.55M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, physical 5%, earth 8%) instead of the Ethereal Coned Hat, with Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (7.63M). Best safe profit: Prison -3 (3.08M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (34%) | Too heavy (196%) | 7.63M | 3.78M | 831k | 2.94M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (36%) | Too heavy (195%) | 6.88M | 2.32M | 940k | 1.38M | 3.0 | **more than one potion a second: not huntable like this**; Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (53%) | Too heavy (236%) | 8.08M | 4.79M | 1.12M | 3.68M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (64%) | Too heavy (324%) | 7.51M | 3.00M | 1.93M | 1.07M | 6.0 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (65%) | Too heavy (305%) | 7.21M | 4.15M | 1.58M | 2.57M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (108%) | Too heavy (710%) | 8.47M | 5.18M | 4.94M | 240k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.42M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (203%) | Too heavy (1187%) | 7.86M | 4.19M | 8.46M | -4.27M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.39M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (169%) | Too heavy (887%) | 7.51M | 5.08M | 6.29M | -1.21M | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: -83k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (181%) | Too heavy (1000%) | 7.50M | 4.73M | 6.91M | -2.18M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -510k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (167%) | Too heavy (974%) | 7.30M | 3.70M | 6.75M | -3.04M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -723k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (111%) | Too heavy (870%) | 7.21M | 4.20M | 6.06M | -1.86M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -251k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (138%) | Too heavy (736%) | 7.17M | 4.55M | 5.17M | -614k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -346k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (186%) | Too heavy (1015%) | 6.83M | 5.43M | 7.23M | -1.80M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -476k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (116%) | Too heavy (468%) | 6.73M | 1.09M | 2.96M | -1.87M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -582k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (201%) | Too heavy (1266%) | 4.74M | 2.61M | 8.96M | -6.35M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.43M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, physical 5%, earth 8%) instead of the Ethereal Coned Hat, with Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (7.81M). Best safe profit: Prison -3 (3.16M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (32%) | Too heavy (189%) | 7.81M | 3.87M | 811k | 3.05M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Safe (40%) | Too heavy (180%) | 7.03M | 3.35M | 898k | 2.45M | 4.4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (50%) | Too heavy (226%) | 8.30M | 4.92M | 1.06M | 3.87M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (60%) | Too heavy (324%) | 7.84M | 3.13M | 1.96M | 1.17M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.25M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (61%) | Too heavy (297%) | 7.47M | 4.30M | 1.53M | 2.77M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (102%) | Too heavy (680%) | 8.69M | 5.31M | 4.81M | 499k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.64M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (192%) | Too heavy (1151%) | 8.11M | 4.32M | 8.38M | -4.05M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.24M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (159%) | Too heavy (855%) | 7.75M | 5.24M | 6.17M | -935k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 148k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (171%) | Too heavy (967%) | 7.72M | 4.87M | 6.81M | -1.94M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -341k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (157%) | Too heavy (941%) | 7.51M | 3.81M | 6.64M | -2.83M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -581k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (105%) | Too heavy (845%) | 7.47M | 4.35M | 6.00M | -1.64M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: -93k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (130%) | Too heavy (708%) | 7.38M | 4.69M | 5.05M | -359k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: -152k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (175%) | Too heavy (979%) | 7.06M | 5.62M | 7.10M | -1.49M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -278k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (110%) | Too heavy (452%) | 6.96M | 1.12M | 2.87M | -1.74M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -530k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (190%) | Too heavy (1225%) | 4.88M | 2.69M | 8.84M | -6.16M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.31M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, physical 5%, earth 8%) instead of the Ethereal Coned Hat, with Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (8.07M). Best safe profit: Prison -3 (3.27M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (30%) | Too heavy (186%) | 8.07M | 4.00M | 786k | 3.21M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (32%) | Too heavy (182%) | 7.17M | 2.42M | 881k | 1.54M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (47%) | Too heavy (220%) | 8.46M | 5.02M | 973k | 4.04M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (57%) | Too heavy (315%) | 7.98M | 3.19M | 1.86M | 1.32M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.40M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (58%) | Too heavy (290%) | 7.63M | 4.39M | 1.44M | 2.95M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (96%) | Too heavy (669%) | 8.93M | 5.46M | 4.73M | 728k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 1.85M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (182%) | Too heavy (1126%) | 8.32M | 4.43M | 8.24M | -3.81M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -1.09M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (151%) | Too heavy (839%) | 7.96M | 5.38M | 6.08M | -695k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 354k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (162%) | Too heavy (948%) | 7.93M | 5.00M | 6.70M | -1.70M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -179k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (149%) | Too heavy (920%) | 7.70M | 3.90M | 6.51M | -2.61M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -447k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (99%) | Too heavy (829%) | 7.66M | 4.47M | 5.90M | -1.43M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 53k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (123%) | Too heavy (695%) | 7.58M | 4.81M | 4.95M | -140k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 14k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (166%) | Too heavy (960%) | 7.25M | 5.76M | 6.99M | -1.23M | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: -110k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (104%) | Too heavy (446%) | 7.17M | 1.16M | 2.80M | -1.64M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -486k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (180%) | Too heavy (1205%) | 5.03M | 2.77M | 8.76M | -5.99M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.19M/h |

No numbers here: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, physical 5%, earth 8%) instead of the Ethereal Coned Hat, with Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems and Forge tiers (each tier adds onslaught, ruse or momentum). **Rotation, imbuements:** as 600–800.

Best safe XP: Winter Court (8.14M). Best safe profit: Prison -3 (3.36M).

| Instance | From level | Danger | Steady | Raw XP/h | Loot/h | Supplies/h | Profit/h | Pull | Notes |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Safe (28%) | Too heavy (177%) | 8.14M | 4.03M | 751k | 3.28M | 5.6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; takes 96% of physical damage but 114% of earth: an earth-bond weapon fits better |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Safe (31%) | Too heavy (177%) | 7.36M | 2.48M | 855k | 1.63M | 3.0 | Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Hard (45%) | Too heavy (212%) | 8.62M | 5.11M | 937k | 4.18M | 4.8 | **more than one potion a second: not huntable like this**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Hard (54%) | Too heavy (303%) | 8.12M | 3.24M | 1.76M | 1.48M | 6.2 | **more than one potion a second: not huntable like this**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; most profit with pulls of up to 6: 1.56M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Hard (55%) | Too heavy (282%) | 7.85M | 4.52M | 1.36M | 3.16M | 3.1 | **more than one potion a second: not huntable like this**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Deadly (91%) | Too heavy (646%) | 9.14M | 5.59M | 4.62M | 966k | 6.8 | **more than one potion a second: not huntable like this**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; most profit with pulls of up to 3: 2.06M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Deadly (172%) | Too heavy (1092%) | 8.55M | 4.56M | 8.13M | -3.57M | 3.9 | **more than one potion a second: not huntable like this**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; takes 100% of physical damage but 118% of earth: an earth-bond weapon fits better; most profit one group at a time: -934k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Deadly (143%) | Too heavy (814%) | 8.19M | 5.54M | 5.99M | -450k | 4.9 | **more than one potion a second: not huntable like this**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; most profit with pulls of up to 2: 568k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Deadly (154%) | Too heavy (920%) | 8.17M | 5.15M | 6.60M | -1.45M | 3.5 | **more than one potion a second: not huntable like this**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; most profit one group at a time: -13k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Deadly (141%) | Too heavy (894%) | 7.93M | 4.02M | 6.43M | -2.40M | 3.6 | **more than one potion a second: not huntable like this**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; most profit one group at a time: -300k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Deadly (94%) | Too heavy (804%) | 7.88M | 4.59M | 5.80M | -1.21M | 6.1 | **more than one potion a second: not huntable like this**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; most profit one group at a time: 210k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Deadly (117%) | Too heavy (671%) | 7.74M | 4.92M | 4.83M | 89k | 4.7 | **more than one potion a second: not huntable like this**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; most profit one group at a time: 192k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Deadly (157%) | Too heavy (932%) | 7.45M | 5.93M | 6.89M | -965k | 4.4 | **more than one potion a second: not huntable like this**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; most profit one group at a time: 66k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Deadly (98%) | Too heavy (432%) | 7.34M | 1.18M | 2.71M | -1.52M | 2.7 | **more than one potion a second: not huntable like this**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; most profit one group at a time: -441k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Deadly (171%) | Too heavy (1169%) | 5.17M | 2.85M | 8.65M | -5.80M | 3.4 | **more than one potion a second: not huntable like this**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; takes 67% of physical damage but 118% of energy: an energy-bond weapon fits better; most profit one group at a time: -2.06M/h |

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
