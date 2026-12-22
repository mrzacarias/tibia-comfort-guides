# Hunts instanciadas do King Aslan: monk (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um monk solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../game_mechanics_ptbr.md#como-os-números-são-feitos), adaptado para monk e calibrado com hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o monk típico aguenta com segurança: 50: nenhuma segura; 100: 980k (Stonerefiner); 150: 1,82M (Hero Fortress); 200: 1,92M (Hero Fortress); 250: 2,21M (Iksupan); 300: 2,58M (Iksupan); 400: 3,79M (Roshamuul); 500: 5,47M (Asura Mirror); 600: 5,66M (Asura Mirror); 800: 7,49M (Winter Court); 1000: 8,14M (Winter Court).
- **Perigo:** um monk tem mais ou menos dois terços da vida de um knight e luta colado. Instâncias que batem forte demais ficam **Difíceis** (a sua vida cai de 40% a 80% na pior rodada, com a cura contada) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O monk testado caçou a instância de Heroes mais ou menos nos levels 206 a 217, onde ela aparece como Segura (uns 16% no 200).
- **O bond elemental da arma decide muito.** Uma arma de monk transforma o seu dano no elemento do bond dela. Nas hunts de Heroes testadas, uma arma com bond de earth (sai of enlightenment) matou um terço mais devagar que uma física (pair of iron fists, 8,9k nos NPCs), porque Heroes recebem 50% de earth e 90% de físico. Os números usam bond físico; as Notas avisam quando os monstros de uma instância recebem bem mais earth ou energy, e lá esse bond serve melhor.
- **O macro que os números usam** (o macro helper do King Aslan, 5 slots de ataque):
  1. Spiritual Outburst (`exori gran mas nia`) com 1+ (a partir do level 300, magia da Roda do Destino), primeiro.
  2. Sweeping Takedown (`exori mas nia`) com 1+ (a partir do 60).
  3. Greater Flurry of Blows (`exori gran mas pug`) com 1+ (a partir do 90).
  4. Chained Penance (`exori med pug`) com 1+ (a partir do 70).
  5. Thousand Fist Blows (`exori mas amp pug`) com 1+ (a partir do 120). Abaixo do 120, o Flurry of Blows (`exori mas pug`) com 1+ ocupa o slot dele; abaixo do 70, Double Jab (`exori pug`) com 1+ e Greater Tiger Clash (`exori nia`) com 2+ ocupam os slots livres.
  - Stance: Virtue of Harmony (`utori virtu`): cada spender deixa 1 de harmony, então o próximo vem mais cedo.
  - Cura: `exura` com 95% de vida, `exura gran` com 85%, `exura gran tio` com 65%; great mana potion com 60% de mana, strong health potion com 50% de vida. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **Por que os spenders vêm primeiro:** spenders gastam toda a sua harmony (até 5 pontos, mais dano por ponto) e cortam o cooldown dos builders em 2 segundos por ponto, então eles nunca devem esperar atrás de um builder. Essa ordem e essa stance vêm de um vídeo-guia de monk de 2026; o monk testado no 293 matou 2.230 por hora com elas (2,50M de Raw XP), uns 15% acima da estimativa do macro antigo para esse level.
- **Sem imbuements nos números** (como nas hunts testadas). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o guia separa cada kill em luta e andar + lootear. Em três hunts testadas com a arma física (instância de Heroes mais ou menos no 215 e no 293, Asura Mirror no 345), as lutas reais foram 2,1 vezes mais rápidas que as do modelo perto do level 220 e 3,35 vezes a partir do 300 (linha reta entre os dois, fixo fora disso: equipamento, Wheel e macros somam dano que o modelo não acompanha), e andar + lootear levou 0,9 segundo por kill (loot em área, instância privada cheia; o modelo conta uns 2,7). Então instâncias com lutas longas (monstros com muita vida) ganham menos que as lutas curtas dos Heroes. Kills, XP, loot e supplies por hora seguem isso, até onde o respawn deixa; as três hunts ficam a até 1% do guia. Os supplies por kill caem para 82%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Os números deste guia
Como o modelo funciona: [Mecânicas do jogo](../game_mechanics_ptbr.md#como-os-números-são-feitos). O que este guia acrescenta:

- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um monk típico: fist fighting na curva de skill dos guias públicos, magic level como o de um paladin, o equipamento de monk das estimativas públicas, a vida da Roda do Destino, a melhor arma de fist que um NPC vende abaixo do level 80 e um pair of iron fists (ataque 38, bond físico) a partir do 80, sem imbuements. O dano das magias usa as fórmulas de monk do Canary (o King Aslan roda em Canary): base power x fist fighting x ataque da arma mais level / 5, a harmony como o Canary conta, e o Thousand Fist Blows (que não está no Canary) pelo base power do TibiaWiki. Cada ponto de harmony ganho ou gasto cura um pouco; os números contam isso.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) com 10 monstros (ou quantos os spawns deixam juntar) em você (5 no corpo a corpo, o resto à distância, na mistura de sempre da instância): cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura gran tio`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida (meio box, como nas hunts testadas: melee inteiro de no máximo 5 monstros). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- **Contínuo** é o dano que você toma por hora comparado com a sua magia de cura mais forte usada a cada segundo (100%: ela cura sem parar só para acompanhar; acima disso, as potions cobrem o resto). **Leve** é até 75%, **Pesado** até 150%, **Pesado demais** acima: nem a magia e uma potion por segundo dão conta direito.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O monk típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas) e continua com a arma do level 80, então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes) com sai of enlightenment (bond de earth), level 206, fist 88, 19,5 minutos, dezembro de 2026: 330 kills (Hero 137, Vicious Squire 112, Renegade Knight 48, Vile Grandmaster 30, Lich 3) = 1.016 por hora, **1,14M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki), 252k de supplies e 612k de cura por hora; o loot valeu uns 633k por hora em preço de NPC. O macro testado: Greater Flurry of Blows, Flurry of Blows e Thousand Fist Blows com 3+, Sweeping Takedown com 4+, Chained Penance com 1+; cura `exura gran` 85%, `exura gran tio` 70%; Virtue of Justice; meio box, sem imbuements.
- **Hero Fortress de novo**, o mesmo monk e sai logo depois, level ~210 a 213, 16,2 minutos: 315 kills = 1.165 por hora, **1,31M de Raw XP por hora**, 256k de supplies e 594k de cura por hora; loot de uns 651k por hora em preço de NPC.
- **Hero Fortress com pair of iron fists** (bond físico, ataque 38), o mesmo monk logo depois, level ~213 a 217, 15,8 minutos: 433 kills (Hero 180, Vicious Squire 153, Renegade Knight 60, Vile Grandmaster 36, Lich 4) = 1.648 por hora, **1,84M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 235k de supplies (143 por kill contra 234 com a sai) e 515k de cura por hora; loot de uns 775k por hora em preço de NPC. O modelo antes da calibração, no 215: 668 kills por hora e 163 gold de potions por kill. Esta hunt define o ponto do level 215 do ritmo e os supplies; as hunts com a sai conferem (os supplies por kill batem; o modelo lê o bond de earth um pouco mais leve do que as hunts mostraram).
- **Hero Fortress no level 293** (fist 95), 9 de dezembro, 12,9 minutos, com o macro acima (o Spiritual Outburst ainda não sai: ele precisa do 300) e Virtue of Harmony: 480 kills (Hero 199, Vicious Squire 164, Renegade Knight 69, Vile Grandmaster 43, Lich 5) = 2.230 por hora, **2,50M de Raw XP por hora**, 282k de supplies (126 por kill) e 454k de cura por hora; loot de uns 830k por hora em preço de NPC. O modelo antes da calibração, no 293: 727 kills por hora e 164 gold de potions por kill. Esta hunt define o ponto do level 300.
- Para comparar, na mesma instância: um knight level 235 fez 1,70M de Raw XP por hora (1,96M com Blood Rage), um sorcerer level 214 a 225 uns 1,9M, um paladin level 211 a 227 com diamond arrows uns 1,98M (os outros guias).

## Levels 50–100

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Nunchaku of Enlightenment (50: ataque 33, fist +1, 1 slot; 50k na Enpa-Deia Pema), depois Pair of Iron Fists (80: ataque 38, 2 slots) ou Sai of Enlightenment (100: ataque 40, fist +1, 1 slot; 100k na Enpa-Deia Pema); Coned Hat of Enlightenment (70: fist +1; 70k) ou Demon Helmet; Legs of Wisdom (80: fist +1, energia 3%) ou Zaoan Legs; Yalahari Footwraps (80: fist +2, morte 3%) ou Badger Boots; Gearwheel Chain (75), Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Nunchaku, Plain Monk Robe ou Heat Core, Zaoan Legs, Royal Helmet, Boots of Haste, Harmony Amulet.
- **Impacto:** Nunchaku para Pair of Iron Fists dá uns +21% de dano de magia no level 80 (fist 76); Sai of Enlightenment dá uns +29% sobre o Nunchaku no 100.

Nenhuma instância é segura para o monk típico no 50; a menos perigosa: Cyclop Edron (42% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (57%) | Leve (68%) | 515k | 370k | 168k | 203k | 3,5 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (76%) | Pesado (140%) | 450k | 230k | 305k | -75k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19%; mais lucro com puxadas de até 2: -24k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Difícil (42%) | Leve (55%) | 305k | 93k | 111k | -18k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (621%) | Pesado demais (1244%) | 860k | 532k | 1,55M | -1,02M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -734k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Mortal (167%) | Pesado demais (242%) | 496k | 0 | 471k | -471k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -297k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (125%) | Pesado demais (330%) | 446k | 235k | 583k | -347k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; mais lucro um grupo por vez: -227k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Nunchaku of Enlightenment (50: ataque 33, fist +1, 1 slot; 50k na Enpa-Deia Pema), depois Pair of Iron Fists (80: ataque 38, 2 slots) ou Sai of Enlightenment (100: ataque 40, fist +1, 1 slot; 100k na Enpa-Deia Pema); Coned Hat of Enlightenment (70: fist +1; 70k) ou Demon Helmet; Legs of Wisdom (80: fist +1, energia 3%) ou Zaoan Legs; Yalahari Footwraps (80: fist +2, morte 3%) ou Badger Boots; Gearwheel Chain (75), Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Nunchaku, Plain Monk Robe ou Heat Core, Zaoan Legs, Royal Helmet, Boots of Haste, Harmony Amulet.
- **Impacto:** Nunchaku para Pair of Iron Fists dá uns +21% de dano de magia no level 80 (fist 76); Sai of Enlightenment dá uns +29% sobre o Nunchaku no 100.

Melhor XP segura: Stonerefiner (980k). Melhor lucro seguro: Stonerefiner (533k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (21%) | Leve (12%) | 980k | 704k | 171k | 533k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (27%) | Leve (25%) | 924k | 473k | 208k | 265k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (17%) | Leve (8%) | 489k | 149k | 137k | 12k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (74%) | Leve (70%) | 1,65M | 0 | 594k | -594k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -79k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (55%) | Leve (64%) | 1,63M | 860k | 410k | 450k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (313%) | Pesado demais (292%) | 2,68M | 1,66M | 1,25M | 411k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro com puxadas de até 4: 440k/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (242%) | Pesado (143%) | 7k | 4k | 908k | -904k | 1,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; recebe 15% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |

## Levels 150–200

**Gear**

- **Realista:** Umbral Katar (120: ataque 40, fist +2, 1 slot), Depth Claws (135: fist +2, 2 slots) ou Bambus Jo (150: fist +2, 2 slots); Gnomish Cuirass (150: fist +3, físico 2%) ou Robe of Enlightenment (150: fist +3, magic level +1, gelo 4%; 150k na Enpa-Deia Pema); Jade Conical Hat (110: fist +2, gelo 4%), depois Dark Vision Bandana (180: fist +2, 2 slots); Jungle Survivor Legs (130: fist +1, fogo 4%); Gnomish Footwraps (150: fist +2, físico 2%); Foxtail Amulet (100: físico 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), missão The Curse Spreads), Butterfly Ring.
- **Barato:** fique com o gear do 50–120: Sai of Enlightenment ou Pair of Iron Fists, Coned Hat of Enlightenment, Legs of Wisdom, Yalahari Footwraps, Gearwheel Chain, Butterfly Ring.
- **Impacto:** a hunt pesa mais que o gear aqui. Sai of Enlightenment para Bambus Jo é só uns +1% de dano de magia no level 150 (fist 89); uma armadura com fist +3 soma uns +3%.

Melhor XP segura: Hero Fortress (1,82M). Melhor lucro seguro: Hero Fortress (612k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (30%) | Leve (48%) | 1,82M | 960k | 350k | 610k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (25%) | Leve (40%) | 1,41M | 687k | 306k | 381k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (13%) | Leve (8%) | 1,00M | 719k | 183k | 536k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (16%) | Leve (18%) | 945k | 484k | 179k | 305k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (11%) | Leve (6%) | 528k | 161k | 133k | 28k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (44%) | Leve (55%) | 1,65M | 0 | 460k | -460k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -36k/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (149%) | Pesado (132%) | 2,29M | 1,74M | 706k | 1,03M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (239%) | Pesado demais (225%) | 1,33M | 719k | 1,15M | -430k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -319k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

**Gear**

- **Realista:** Cobra Bo (250: ataque 42, fist +4, 2 slots) ou Lion Claws (270: ataque 43, fist +4); Stoic Iks Robe (250: fist +4, físico 2%, energia 5%, 2 slots) ou um robe elemental (200: fist +4, +8% contra um elemento, −8% contra outro); Norcferatu Bonehood (230: fist +2, físico 2%, gelo 5%, 2 slots); Norcferatu Fleshguards (230: fist +2, morte 4%); Iks Footwraps (250: fist +2, fogo 4%); Foxtail Amulet, Butterfly Ring.
- **Barato:** Umbral Katar ou Depth Claws, Robe of Enlightenment, Dark Vision Bandana, Jungle Survivor Legs, Gnomish Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** Bambus Jo para Lion Claws dá uns +10% de dano de magia no level 250 (fist 98); Cobra Bo uns +7%.

Melhor XP segura: Hero Fortress (1,92M). Melhor lucro seguro: Hero Fortress (720k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (20%) | Leve (38%) | 1,92M | 1,01M | 293k | 720k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (31%) | Leve (46%) | 1,85M | 0 | 414k | -414k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -7k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (17%) | Leve (31%) | 1,47M | 716k | 258k | 458k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | Leve (6%) | 981k | 705k | 180k | 525k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (12%) | Leve (14%) | 967k | 495k | 168k | 327k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (8%) | Leve (4%) | 518k | 158k | 123k | 35k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (109%) | Pesado (108%) | 2,50M | 1,90M | 604k | 1,29M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (178%) | Pesado demais (191%) | 1,53M | 824k | 1,06M | -236k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 3: -162k/h |

Sem números aqui: Burster Spectre.

## Levels 250–300

**Gear**

- **Realista:** Cobra Bo (250: ataque 42, fist +4, 2 slots) ou Lion Claws (270: ataque 43, fist +4); Stoic Iks Robe (250: fist +4, físico 2%, energia 5%, 2 slots) ou um robe elemental (200: fist +4, +8% contra um elemento, −8% contra outro); Norcferatu Bonehood (230: fist +2, físico 2%, gelo 5%, 2 slots); Norcferatu Fleshguards (230: fist +2, morte 4%); Iks Footwraps (250: fist +2, fogo 4%); Foxtail Amulet, Butterfly Ring.
- **Barato:** Umbral Katar ou Depth Claws, Robe of Enlightenment, Dark Vision Bandana, Jungle Survivor Legs, Gnomish Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** Bambus Jo para Lion Claws dá uns +10% de dano de magia no level 250 (fist 98); Cobra Bo uns +7%.

Melhor XP segura: Iksupan (2,21M). Melhor lucro seguro: Iksupan (1,36M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | Leve (44%) | 2,21M | 1,73M | 367k | 1,36M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (15%) | Leve (38%) | 2,21M | 1,16M | 297k | 866k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (14%) | Leve (29%) | 1,57M | 766k | 241k | 524k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (8%) | Leve (6%) | 1,08M | 773k | 197k | 576k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (10%) | Leve (13%) | 1,04M | 535k | 176k | 360k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (24%) | Leve (57%) | 958k | 0 | 190k | -190k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (73%) | Pesado (115%) | 4,05M | 1,69M | 659k | 1,03M | 4,1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (57%) | Pesado (143%) | 2,85M | 1,85M | 819k | 1,03M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (71%) | Pesado (101%) | 2,76M | 1,76M | 662k | 1,10M | 1,7 | Fury 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (122%) | Pesado demais (290%) | 4,66M | 2,31M | 1,51M | 803k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 3: 868k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (223%) | Pesado demais (491%) | 4,62M | 1,85M | 2,79M | -942k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -795k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (129%) | Pesado demais (209%) | 3,93M | 1,95M | 1,14M | 815k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (131%) | Pesado demais (264%) | 3,87M | 1,31M | 1,45M | -146k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 2: -77k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (117%) | Pesado demais (223%) | 3,80M | 2,31M | 1,25M | 1,06M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (127%) | Pesado demais (256%) | 3,02M | 1,45M | 1,44M | 7k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro com puxadas de até 2: 37k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (87%) | Pesado demais (171%) | 2,85M | 1,71M | 1,05M | 657k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (149%) | Pesado demais (297%) | 2,77M | 1,24M | 1,74M | -498k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -261k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (223%) | Pesado demais (386%) | 2,30M | 1,16M | 2,12M | -960k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -576k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (108%) | Pesado demais (250%) | 297k | 148k | 1,42M | -1,27M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; recebe 35% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |

## Levels 300–350

**Gear**

- **Realista:** Falcon Sai (300: ataque 43, fist +4, 2 slots) ou Amber Kusarigama (330: ataque 44, fist +4, magic level +1); Merudri Battle Mail (300: fist +4, magic level +1, terra 10%) ou Stag Robe (350: fist +4, físico 4%); Demon Mengu (300: fist +2, magic level +1, físico 2%, morte 6%); Mutant Hide Trousers (300: fist +2, magic level +1, físico 2%, terra 5%); Stag Footwraps (350: fist +2, físico 2%, morte 3%); Foxtail Amulet, Butterfly Ring.
- **Barato:** Lion Claws (tão forte quanto a Falcon Sai), Stoic Iks Robe, Norcferatu Bonehood, Norcferatu Fleshguards, Iks Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** Lion Claws para Amber Kusarigama é só uns +2% no level 350 (fist 102); Powerful Punch (+4 de fist) dá uns +4%, então gaste antes em imbuements.

Melhor XP segura: Iksupan (2,58M). Melhor lucro seguro: Iksupan (1,56M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (30%) | Leve (49%) | 2,58M | 2,01M | 448k | 1,56M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | Leve (41%) | 2,50M | 1,32M | 348k | 970k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (20%) | Leve (36%) | 1,74M | 768k | 266k | 502k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (7%) | Leve (6%) | 1,19M | 854k | 242k | 611k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (8%) | Leve (14%) | 1,13M | 579k | 211k | 368k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (61%) | Pesado (131%) | 4,84M | 2,02M | 786k | 1,23M | 4,1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (72%) | Pesado demais (203%) | 3,55M | 2,13M | 1,27M | 858k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (72%) | Pesado (128%) | 3,51M | 2,67M | 748k | 1,92M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (47%) | Pesado demais (169%) | 3,51M | 2,28M | 1,02M | 1,26M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (59%) | Pesado (119%) | 3,39M | 2,17M | 831k | 1,33M | 1,7 | Fury 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (101%) | Pesado demais (336%) | 5,72M | 2,83M | 1,79M | 1,04M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,10M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (186%) | Pesado demais (568%) | 5,67M | 2,26M | 3,34M | -1,08M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -917k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (109%) | Pesado demais (318%) | 4,87M | 1,64M | 1,81M | -163k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 2: -84k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (107%) | Pesado demais (246%) | 4,84M | 2,40M | 1,37M | 1,03M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (97%) | Pesado demais (298%) | 4,72M | 2,88M | 1,75M | 1,13M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,37M/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (105%) | Pesado demais (309%) | 3,81M | 1,83M | 1,80M | 26k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro com puxadas de até 2: 60k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (124%) | Pesado demais (358%) | 3,52M | 1,58M | 2,17M | -596k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -317k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (186%) | Pesado demais (466%) | 2,90M | 1,46M | 2,65M | -1,19M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -716k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (90%) | Pesado demais (316%) | 371k | 183k | 1,85M | -1,67M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |

## Levels 350–400

**Gear**

- **Realista:** Falcon Sai (300: ataque 43, fist +4, 2 slots) ou Amber Kusarigama (330: ataque 44, fist +4, magic level +1); Merudri Battle Mail (300: fist +4, magic level +1, terra 10%) ou Stag Robe (350: fist +4, físico 4%); Demon Mengu (300: fist +2, magic level +1, físico 2%, morte 6%); Mutant Hide Trousers (300: fist +2, magic level +1, físico 2%, terra 5%); Stag Footwraps (350: fist +2, físico 2%, morte 3%); Foxtail Amulet, Butterfly Ring.
- **Barato:** Lion Claws (tão forte quanto a Falcon Sai), Stoic Iks Robe, Norcferatu Bonehood, Norcferatu Fleshguards, Iks Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** Lion Claws para Amber Kusarigama é só uns +2% no level 350 (fist 102); Powerful Punch (+4 de fist) dá uns +4%, então gaste antes em imbuements.

Melhor XP segura: Roshamuul (3,71M). Melhor lucro seguro: Iksupan (1,61M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (39%) | Pesado demais (160%) | 3,71M | 2,41M | 957k | 1,46M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (25%) | Leve (46%) | 2,61M | 2,03M | 427k | 1,61M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | Leve (37%) | 2,54M | 1,34M | 327k | 1,01M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | Leve (32%) | 1,76M | 774k | 252k | 521k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (6%) | Leve (5%) | 1,19M | 854k | 242k | 611k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (7%) | Leve (12%) | 1,13M | 579k | 211k | 368k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (52%) | Pesado (127%) | 5,09M | 2,12M | 742k | 1,38M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (61%) | Pesado demais (190%) | 3,69M | 2,21M | 1,15M | 1,06M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (61%) | Pesado (120%) | 3,65M | 2,77M | 691k | 2,08M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (50%) | Pesado (108%) | 3,39M | 2,17M | 773k | 1,39M | 1,7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (77%) | Pesado demais (328%) | 406k | 202k | 2,43M | -2,23M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,98M/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (87%) | Pesado demais (319%) | 6,00M | 2,97M | 1,68M | 1,29M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,35M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (159%) | Pesado demais (536%) | 5,90M | 2,36M | 3,21M | -849k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -717k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (93%) | Pesado demais (299%) | 5,09M | 1,72M | 1,69M | 31k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 2: 95k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (92%) | Pesado demais (229%) | 4,98M | 2,47M | 1,24M | 1,23M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (83%) | Pesado demais (279%) | 4,91M | 2,99M | 1,61M | 1,38M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,61M/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (90%) | Pesado demais (292%) | 4,00M | 1,92M | 1,68M | 235k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (106%) | Pesado demais (338%) | 3,68M | 1,65M | 2,06M | -405k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro com puxadas de até 2: -164k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (159%) | Pesado demais (440%) | 3,03M | 1,53M | 2,53M | -994k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -574k/h |

## Levels 400–450

**Gear**

- **Realista:** Soulkamas (400: ataque 44, fist +4, magic level +1, 3 slots), depois Crypt Strike (450: ataque 45, 3 slots); Soulgarb (400: fist +4, magic level +2, físico 4%, gelo 8%), Ethereal Coned Hat (400: fist +3, magic level +2, físico 4%, fogo 8%), Sanguine Trousers (500: fist +4, magic level +2, físico 4%, energia 8%), Soulsoles (400: fist +3, speed +20, físico 3%, gelo 6%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de fist e proteção a mais é lucro. Uma arma de 3 slots leva Void, Vampirism e Punch.

Melhor XP segura: Roshamuul (3,79M). Melhor lucro seguro: Iksupan (1,73M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (75%) | Pesado demais (298%) | 6,13M | 3,03M | 1,57M | 1,47M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,49M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (45%) | Pesado (119%) | 5,20M | 2,17M | 695k | 1,47M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (80%) | Pesado demais (216%) | 5,14M | 2,55M | 1,15M | 1,40M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (72%) | Pesado demais (263%) | 5,07M | 3,08M | 1,51M | 1,58M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,80M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (76%) | Pesado demais (314%) | 4,79M | 2,89M | 1,75M | 1,15M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14%; mais lucro com puxadas de até 3: 1,17M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (74%) | Pesado demais (185%) | 4,50M | 2,78M | 858k | 1,93M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (113%) | Pesado demais (352%) | 6,40M | 3,80M | 2,09M | 1,70M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; mais lucro com puxadas de até 4: 1,74M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (140%) | Pesado demais (430%) | 5,37M | 3,09M | 2,44M | 656k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 691k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (93%) | Pesado demais (267%) | 5,29M | 2,52M | 1,53M | 990k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (83%) | Pesado demais (282%) | 5,22M | 2,62M | 1,61M | 1,01M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,09M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (108%) | Pesado demais (354%) | 4,58M | 2,56M | 2,01M | 548k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 634k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (81%) | Pesado demais (205%) | 4,12M | 2,49M | 1,19M | 1,30M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (114%) | Pesado demais (338%) | 4,02M | 2,48M | 1,91M | 570k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 637k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (137%) | Pesado demais (581%) | 3,94M | 2,25M | 3,44M | -1,19M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -564k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (129%) | Pesado demais (414%) | 3,85M | 2,52M | 2,38M | 140k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 321k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (86%) | Pesado demais (295%) | 3,77M | 2,57M | 1,78M | 787k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 909k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (106%) | Pesado demais (254%) | 3,70M | 2,23M | 1,44M | 788k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realista:** Soulkamas (400: ataque 44, fist +4, magic level +1, 3 slots), depois Crypt Strike (450: ataque 45, 3 slots); Soulgarb (400: fist +4, magic level +2, físico 4%, gelo 8%), Ethereal Coned Hat (400: fist +3, magic level +2, físico 4%, fogo 8%), Sanguine Trousers (500: fist +4, magic level +2, físico 4%, energia 8%), Soulsoles (400: fist +3, speed +20, físico 3%, gelo 6%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de fist e proteção a mais é lucro. Uma arma de 3 slots leva Void, Vampirism e Punch.

Melhor XP segura: Asura Mirror (5,29M). Melhor lucro seguro: Iksupan (1,75M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | Pesado (111%) | 5,29M | 2,20M | 652k | 1,55M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (67%) | Pesado demais (284%) | 6,36M | 3,15M | 1,46M | 1,68M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,71M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (72%) | Pesado demais (270%) | 5,45M | 1,84M | 1,48M | 355k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 3: 405k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (74%) | Pesado demais (269%) | 5,40M | 2,71M | 1,51M | 1,20M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,28M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (71%) | Pesado demais (203%) | 5,26M | 2,61M | 1,04M | 1,57M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (64%) | Pesado demais (250%) | 5,24M | 3,19M | 1,39M | 1,80M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,01M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (67%) | Pesado demais (299%) | 4,96M | 3,00M | 1,65M | 1,35M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (72%) | Pesado demais (198%) | 4,32M | 2,61M | 1,11M | 1,49M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (76%) | Pesado demais (282%) | 3,92M | 2,67M | 1,69M | 988k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,11M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (101%) | Pesado demais (335%) | 6,63M | 3,93M | 1,99M | 1,94M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; mais lucro com puxadas de até 4: 1,98M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (125%) | Pesado demais (408%) | 5,54M | 3,19M | 2,32M | 870k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 903k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (82%) | Pesado demais (254%) | 5,46M | 2,60M | 1,43M | 1,17M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (95%) | Pesado demais (338%) | 4,75M | 2,65M | 1,91M | 742k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 828k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (101%) | Pesado demais (320%) | 4,14M | 2,55M | 1,79M | 757k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 821k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (121%) | Pesado demais (554%) | 4,11M | 2,35M | 3,32M | -976k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -418k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (115%) | Pesado demais (396%) | 4,00M | 2,62M | 2,28M | 337k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 513k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (94%) | Pesado demais (242%) | 3,84M | 2,31M | 1,35M | 967k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realista:** Soulkamas (400: ataque 44, fist +4, magic level +1, 3 slots), depois Crypt Strike (450: ataque 45, 3 slots); Soulgarb (400: fist +4, magic level +2, físico 4%, gelo 8%), Ethereal Coned Hat (400: fist +3, magic level +2, físico 4%, fogo 8%), Sanguine Trousers (500: fist +4, magic level +2, físico 4%, energia 8%), Soulsoles (400: fist +3, speed +20, físico 3%, gelo 6%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de fist e proteção a mais é lucro. Uma arma de 3 slots leva Void, Vampirism e Punch.

Melhor XP segura: Asura Mirror (5,47M). Melhor lucro seguro: Roshamuul (1,84M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (35%) | Pesado (106%) | 5,47M | 2,28M | 617k | 1,66M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (60%) | Pesado demais (270%) | 6,54M | 3,24M | 1,35M | 1,89M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (74%) | Pesado demais (243%) | 5,64M | 2,69M | 1,33M | 1,36M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (64%) | Pesado demais (255%) | 5,61M | 1,89M | 1,37M | 522k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 3: 570k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (66%) | Pesado demais (255%) | 5,57M | 2,79M | 1,40M | 1,39M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,47M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (63%) | Pesado demais (196%) | 5,49M | 2,73M | 984k | 1,74M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (57%) | Pesado demais (237%) | 5,40M | 3,29M | 1,28M | 2,01M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,18M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (60%) | Pesado demais (284%) | 5,12M | 3,09M | 1,54M | 1,55M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (65%) | Pesado demais (189%) | 4,47M | 2,70M | 1,06M | 1,64M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (68%) | Pesado demais (269%) | 4,05M | 2,76M | 1,58M | 1,18M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,31M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (90%) | Pesado demais (319%) | 6,84M | 4,06M | 1,87M | 2,18M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; mais lucro com puxadas de até 4: 2,22M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (112%) | Pesado demais (395%) | 5,83M | 3,36M | 2,25M | 1,10M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 1,13M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (86%) | Pesado demais (322%) | 4,90M | 2,74M | 1,80M | 933k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 1,02M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (109%) | Pesado demais (529%) | 4,28M | 2,45M | 3,21M | -765k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -268k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (91%) | Pesado demais (304%) | 4,28M | 2,63M | 1,69M | 946k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 1,01M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (103%) | Pesado demais (375%) | 4,10M | 2,69M | 2,16M | 529k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 696k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (84%) | Pesado demais (233%) | 4,01M | 2,42M | 1,26M | 1,16M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realista:** Soulkamas (400: ataque 44, fist +4, magic level +1, 3 slots), depois Crypt Strike (450: ataque 45, 3 slots); Soulgarb (400: fist +4, magic level +2, físico 4%, gelo 8%), Ethereal Coned Hat (400: fist +3, magic level +2, físico 4%, fogo 8%), Sanguine Trousers (500: fist +4, magic level +2, físico 4%, energia 8%), Soulsoles (400: fist +3, speed +20, físico 3%, gelo 6%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Sai, Merudri Battle Mail, Demon Mengu, Mutant Hide Trousers, Stag Footwraps, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de fist e proteção a mais é lucro. Uma arma de 3 slots leva Void, Vampirism e Punch.

Melhor XP segura: Asura Mirror (5,56M). Melhor lucro seguro: Were Lions (2,48M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (32%) | Pesado (100%) | 5,56M | 2,32M | 578k | 1,74M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (54%) | Pesado demais (256%) | 6,70M | 3,32M | 1,24M | 2,08M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (58%) | Pesado demais (246%) | 5,84M | 1,97M | 1,28M | 692k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 3: 735k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (67%) | Pesado demais (237%) | 5,83M | 2,78M | 1,29M | 1,49M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro com puxadas de até 6: 1,55M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (60%) | Pesado demais (244%) | 5,75M | 2,88M | 1,30M | 1,59M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,65M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (57%) | Pesado demais (185%) | 5,60M | 2,78M | 927k | 1,85M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (52%) | Pesado demais (227%) | 5,60M | 3,41M | 1,18M | 2,23M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,35M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (55%) | Pesado demais (273%) | 5,31M | 3,21M | 1,45M | 1,75M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (78%) | Pesado demais (309%) | 5,07M | 2,83M | 1,70M | 1,12M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 1,21M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (58%) | Pesado demais (181%) | 4,64M | 2,80M | 1,02M | 1,78M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (62%) | Pesado demais (256%) | 4,17M | 2,84M | 1,47M | 1,38M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,50M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (76%) | Pesado demais (223%) | 4,15M | 2,50M | 1,17M | 1,34M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (82%) | Pesado demais (302%) | 7,01M | 4,16M | 1,75M | 2,40M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23%; mais lucro com puxadas de até 4: 2,43M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (101%) | Pesado demais (378%) | 6,01M | 3,46M | 2,15M | 1,32M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 1,34M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (99%) | Pesado demais (510%) | 4,48M | 2,56M | 3,12M | -563k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -122k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (82%) | Pesado demais (292%) | 4,44M | 2,73M | 1,59M | 1,14M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 1,20M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (93%) | Pesado demais (361%) | 4,25M | 2,79M | 2,06M | 723k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 884k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Sanguine Claws (600: ataque 45, fist +4, magic level +2) com Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,66M). Melhor lucro seguro: Were Lions (2,56M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (29%) | Pesado (94%) | 5,66M | 2,36M | 548k | 1,81M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (75%) | Pesado demais (289%) | 7,21M | 4,28M | 1,65M | 2,63M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (49%) | Pesado demais (242%) | 6,83M | 3,38M | 1,12M | 2,26M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (53%) | Pesado demais (236%) | 6,03M | 2,03M | 1,18M | 856k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (61%) | Pesado demais (226%) | 5,96M | 2,84M | 1,18M | 1,66M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro com puxadas de até 6: 1,72M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (54%) | Pesado demais (232%) | 5,89M | 2,96M | 1,19M | 1,76M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,82M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (52%) | Pesado demais (176%) | 5,75M | 2,85M | 882k | 1,97M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (47%) | Pesado demais (214%) | 5,67M | 3,45M | 1,07M | 2,38M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,46M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (50%) | Pesado demais (260%) | 5,44M | 3,29M | 1,35M | 1,94M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (71%) | Pesado demais (296%) | 5,21M | 2,91M | 1,60M | 1,31M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 1,39M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (53%) | Pesado demais (173%) | 4,79M | 2,89M | 980k | 1,91M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (75%) | Pesado demais (278%) | 4,55M | 2,80M | 1,49M | 1,31M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 1,37M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (70%) | Pesado demais (215%) | 4,32M | 2,60M | 1,12M | 1,48M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (57%) | Pesado demais (246%) | 4,31M | 2,94M | 1,37M | 1,57M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,69M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (93%) | Pesado demais (362%) | 6,21M | 3,57M | 2,05M | 1,53M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 1,55M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (90%) | Pesado demais (487%) | 4,63M | 2,64M | 3,00M | -358k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 23k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (85%) | Pesado demais (346%) | 4,38M | 2,87M | 1,96M | 911k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 1,07M/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Sanguine Claws (600: ataque 45, fist +4, magic level +2) com Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,77M). Melhor lucro seguro: Were Lions (2,63M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (26%) | Pesado (90%) | 5,77M | 2,40M | 514k | 1,89M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (69%) | Pesado demais (275%) | 7,38M | 4,38M | 1,53M | 2,84M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (45%) | Pesado demais (231%) | 7,02M | 3,48M | 1,02M | 2,46M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (56%) | Pesado demais (218%) | 6,16M | 2,94M | 1,09M | 1,85M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro com puxadas de até 6: 1,87M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (49%) | Pesado demais (224%) | 6,16M | 2,08M | 1,09M | 985k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (50%) | Pesado demais (222%) | 6,05M | 3,04M | 1,09M | 1,95M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 6: 1,98M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (48%) | Pesado demais (171%) | 6,01M | 2,98M | 848k | 2,13M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (43%) | Pesado demais (205%) | 5,86M | 3,57M | 1,02M | 2,55M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,61M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (46%) | Pesado demais (249%) | 5,61M | 3,39M | 1,25M | 2,14M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (65%) | Pesado demais (282%) | 5,33M | 2,97M | 1,49M | 1,49M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 1,57M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (49%) | Pesado demais (167%) | 4,97M | 3,00M | 949k | 2,05M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (69%) | Pesado demais (268%) | 4,71M | 2,90M | 1,39M | 1,51M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 1,56M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (79%) | Pesado demais (330%) | 4,48M | 2,94M | 1,84M | 1,09M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 1,24M/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (52%) | Pesado demais (236%) | 4,45M | 3,04M | 1,28M | 1,76M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,85M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (64%) | Pesado demais (206%) | 4,44M | 2,68M | 1,08M | 1,60M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (85%) | Pesado demais (347%) | 6,40M | 3,69M | 1,95M | 1,74M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 1,76M/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (83%) | Pesado demais (469%) | 4,80M | 2,74M | 2,90M | -155k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 169k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Sanguine Claws (600: ataque 45, fist +4, magic level +2) com Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Prison -3 (6,02M). Melhor lucro seguro: Prison -3 (2,73M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | Pesado demais (200%) | 6,02M | 3,67M | 985k | 2,68M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,73M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (64%) | Pesado demais (268%) | 7,57M | 4,49M | 1,44M | 3,05M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (42%) | Pesado demais (224%) | 7,16M | 3,55M | 957k | 2,59M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (78%) | Pesado demais (385%) | 7,16M | 2,86M | 2,39M | 473k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 558k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (79%) | Pesado demais (339%) | 6,59M | 3,80M | 1,86M | 1,94M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 1,96M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (45%) | Pesado demais (220%) | 6,38M | 2,15M | 1,05M | 1,10M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (52%) | Pesado demais (213%) | 6,34M | 3,02M | 1,05M | 1,97M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (46%) | Pesado demais (216%) | 6,21M | 3,12M | 1,01M | 2,11M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (44%) | Pesado demais (163%) | 6,03M | 2,99M | 807k | 2,19M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (42%) | Pesado demais (244%) | 5,78M | 3,49M | 1,17M | 2,32M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (60%) | Pesado demais (277%) | 5,51M | 3,07M | 1,41M | 1,66M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 1,75M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (45%) | Pesado demais (164%) | 5,13M | 3,10M | 922k | 2,17M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (77%) | Pesado demais (458%) | 4,96M | 2,83M | 2,80M | 33k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 302k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (64%) | Pesado demais (259%) | 4,81M | 2,96M | 1,30M | 1,66M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 1,72M/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (73%) | Pesado demais (322%) | 4,61M | 3,02M | 1,75M | 1,27M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 1,41M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (59%) | Pesado demais (203%) | 4,61M | 2,78M | 1,05M | 1,73M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (48%) | Pesado demais (231%) | 4,58M | 3,13M | 1,19M | 1,94M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 6: 1,99M/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Sanguine Claws (600: ataque 45, fist +4, magic level +2) com Soulgarb, Ethereal Coned Hat, Sanguine Trousers, Soulsoles e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Winter Court (7,35M). Melhor lucro seguro: Prison -3 (2,87M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | Pesado demais (215%) | 7,35M | 3,64M | 914k | 2,72M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (37%) | Pesado demais (190%) | 6,15M | 3,74M | 941k | 2,80M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,87M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (39%) | Pesado demais (233%) | 5,90M | 3,57M | 1,07M | 2,50M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (59%) | Pesado demais (256%) | 7,74M | 4,59M | 1,33M | 3,26M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | Pesado demais (355%) | 7,26M | 2,90M | 2,17M | 734k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (74%) | Pesado demais (328%) | 6,81M | 3,92M | 1,77M | 2,15M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14%; mais lucro com puxadas de até 4: 2,17M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (42%) | Pesado demais (210%) | 6,53M | 2,20M | 1,01M | 1,19M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (48%) | Pesado demais (203%) | 6,46M | 3,08M | 1,00M | 2,08M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (43%) | Pesado demais (206%) | 6,35M | 3,19M | 960k | 2,22M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (41%) | Pesado demais (156%) | 6,20M | 3,08M | 772k | 2,30M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (56%) | Pesado demais (264%) | 5,62M | 3,14M | 1,30M | 1,84M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro com puxadas de até 4: 1,92M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (42%) | Pesado demais (158%) | 5,30M | 3,20M | 896k | 2,31M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (72%) | Pesado demais (442%) | 5,14M | 2,94M | 2,70M | 232k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 448k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (60%) | Pesado demais (251%) | 4,99M | 3,07M | 1,21M | 1,86M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro com puxadas de até 4: 1,91M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (55%) | Pesado demais (195%) | 4,75M | 2,86M | 1,02M | 1,85M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (68%) | Pesado demais (308%) | 4,71M | 3,09M | 1,64M | 1,45M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 1,58M/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (45%) | Pesado demais (220%) | 4,68M | 3,19M | 1,09M | 2,10M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, físico 5%, terra 8%) no lugar do Ethereal Coned Hat, com Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (7,49M). Melhor lucro seguro: Prison -3 (2,98M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | Pesado demais (205%) | 7,49M | 3,71M | 869k | 2,84M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | Pesado demais (204%) | 6,75M | 2,28M | 975k | 1,30M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (55%) | Pesado demais (246%) | 7,91M | 4,69M | 1,22M | 3,47M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (68%) | Pesado demais (352%) | 7,46M | 2,98M | 2,15M | 824k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 907k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (69%) | Pesado demais (316%) | 7,02M | 4,04M | 1,67M | 2,37M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (115%) | Pesado demais (734%) | 8,24M | 5,03M | 5,03M | 155 | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,20M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (216%) | Pesado demais (1225%) | 7,62M | 4,06M | 8,56M | -4,50M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,53M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (177%) | Pesado demais (915%) | 7,28M | 4,92M | 6,38M | -1,46M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -295k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (193%) | Pesado demais (1033%) | 7,26M | 4,58M | 7,01M | -2,43M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -681k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (177%) | Pesado demais (1007%) | 7,08M | 3,59M | 6,85M | -3,26M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -868k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (118%) | Pesado demais (901%) | 7,02M | 4,09M | 6,18M | -2,08M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -409k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (146%) | Pesado demais (763%) | 6,99M | 4,44M | 5,28M | -846k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -523k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (197%) | Pesado demais (1047%) | 6,62M | 5,27M | 7,32M | -2,06M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -653k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (124%) | Pesado demais (484%) | 6,56M | 1,06M | 3,06M | -2,00M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -633k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (214%) | Pesado demais (1307%) | 4,59M | 2,53M | 9,06M | -6,53M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,55M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, físico 5%, terra 8%) no lugar do Ethereal Coned Hat, com Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (7,63M). Melhor lucro seguro: Prison -3 (3,08M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | Pesado demais (196%) | 7,63M | 3,78M | 831k | 2,94M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | Pesado demais (195%) | 6,88M | 2,32M | 940k | 1,38M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (52%) | Pesado demais (236%) | 8,08M | 4,79M | 1,12M | 3,68M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (64%) | Pesado demais (324%) | 7,51M | 3,00M | 1,93M | 1,07M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (65%) | Pesado demais (305%) | 7,21M | 4,15M | 1,58M | 2,57M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (108%) | Pesado demais (710%) | 8,47M | 5,18M | 4,94M | 240k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,42M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (203%) | Pesado demais (1187%) | 7,86M | 4,19M | 8,46M | -4,27M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,39M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (166%) | Pesado demais (887%) | 7,51M | 5,08M | 6,29M | -1,21M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -83k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (181%) | Pesado demais (1000%) | 7,50M | 4,73M | 6,91M | -2,18M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -510k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (167%) | Pesado demais (974%) | 7,30M | 3,70M | 6,75M | -3,04M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -723k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (111%) | Pesado demais (870%) | 7,21M | 4,20M | 6,06M | -1,86M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -251k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (138%) | Pesado demais (736%) | 7,17M | 4,55M | 5,17M | -614k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -346k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (186%) | Pesado demais (1015%) | 6,83M | 5,43M | 7,23M | -1,80M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -476k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (116%) | Pesado demais (468%) | 6,73M | 1,09M | 2,96M | -1,87M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -582k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (201%) | Pesado demais (1266%) | 4,74M | 2,61M | 8,96M | -6,35M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,43M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, físico 5%, terra 8%) no lugar do Ethereal Coned Hat, com Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (7,81M). Melhor lucro seguro: Prison -3 (3,16M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (32%) | Pesado demais (189%) | 7,81M | 3,87M | 811k | 3,05M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | Pesado demais (180%) | 7,03M | 3,35M | 898k | 2,45M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (49%) | Pesado demais (226%) | 8,30M | 4,92M | 1,06M | 3,87M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (60%) | Pesado demais (324%) | 7,84M | 3,13M | 1,96M | 1,17M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,25M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (61%) | Pesado demais (297%) | 7,47M | 4,30M | 1,53M | 2,77M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (102%) | Pesado demais (680%) | 8,69M | 5,31M | 4,81M | 499k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,64M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (192%) | Pesado demais (1151%) | 8,11M | 4,32M | 8,38M | -4,05M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,24M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (157%) | Pesado demais (855%) | 7,75M | 5,24M | 6,17M | -935k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 148k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (171%) | Pesado demais (967%) | 7,72M | 4,87M | 6,81M | -1,94M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -341k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (157%) | Pesado demais (941%) | 7,51M | 3,81M | 6,64M | -2,83M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -581k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (105%) | Pesado demais (845%) | 7,47M | 4,35M | 6,00M | -1,64M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -93k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (130%) | Pesado demais (708%) | 7,38M | 4,69M | 5,05M | -359k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -152k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (175%) | Pesado demais (979%) | 7,06M | 5,62M | 7,10M | -1,49M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -278k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (110%) | Pesado demais (452%) | 6,96M | 1,12M | 2,87M | -1,74M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -530k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (190%) | Pesado demais (1225%) | 4,88M | 2,69M | 8,84M | -6,16M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,31M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, físico 5%, terra 8%) no lugar do Ethereal Coned Hat, com Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (8,07M). Melhor lucro seguro: Prison -3 (3,27M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | Pesado demais (186%) | 8,07M | 4,00M | 786k | 3,21M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (32%) | Pesado demais (182%) | 7,17M | 2,42M | 881k | 1,54M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (46%) | Pesado demais (220%) | 8,46M | 5,02M | 973k | 4,04M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (57%) | Pesado demais (315%) | 7,98M | 3,19M | 1,86M | 1,32M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,40M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (58%) | Pesado demais (290%) | 7,63M | 4,39M | 1,44M | 2,95M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (96%) | Pesado demais (669%) | 8,93M | 5,46M | 4,73M | 728k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,85M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (182%) | Pesado demais (1126%) | 8,32M | 4,43M | 8,24M | -3,81M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,09M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (148%) | Pesado demais (839%) | 7,96M | 5,38M | 6,08M | -695k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 354k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (162%) | Pesado demais (948%) | 7,93M | 5,00M | 6,70M | -1,70M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -179k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (149%) | Pesado demais (920%) | 7,70M | 3,90M | 6,51M | -2,61M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -447k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (99%) | Pesado demais (829%) | 7,66M | 4,47M | 5,90M | -1,43M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 53k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (123%) | Pesado demais (695%) | 7,58M | 4,81M | 4,95M | -140k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 14k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (166%) | Pesado demais (960%) | 7,25M | 5,76M | 6,99M | -1,23M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -110k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (104%) | Pesado demais (446%) | 7,17M | 1,16M | 2,80M | -1,64M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -486k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (180%) | Pesado demais (1205%) | 5,03M | 2,77M | 8,76M | -5,99M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,19M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Moonsilver Strike Helm (800: fist +4, magic level +3, físico 5%, terra 8%) no lugar do Ethereal Coned Hat, com Sanguine Claws, Soulgarb, Sanguine Trousers, Soulsoles, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (8,14M). Melhor lucro seguro: Prison -3 (3,36M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | Pesado demais (177%) | 8,14M | 4,03M | 751k | 3,28M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (31%) | Pesado demais (177%) | 7,36M | 2,48M | 855k | 1,63M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (44%) | Pesado demais (212%) | 8,62M | 5,11M | 937k | 4,18M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (54%) | Pesado demais (303%) | 8,12M | 3,24M | 1,76M | 1,48M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,56M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (55%) | Pesado demais (282%) | 7,85M | 4,52M | 1,36M | 3,16M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (91%) | Pesado demais (646%) | 9,14M | 5,59M | 4,62M | 966k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 2,06M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (172%) | Pesado demais (1092%) | 8,55M | 4,56M | 8,13M | -3,57M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -934k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (141%) | Pesado demais (814%) | 8,19M | 5,54M | 5,99M | -450k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 568k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (154%) | Pesado demais (920%) | 8,17M | 5,15M | 6,60M | -1,45M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -13k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (141%) | Pesado demais (894%) | 7,93M | 4,02M | 6,43M | -2,40M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -300k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (94%) | Pesado demais (804%) | 7,88M | 4,59M | 5,80M | -1,21M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 210k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (117%) | Pesado demais (671%) | 7,74M | 4,92M | 4,83M | 89k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 192k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (157%) | Pesado demais (932%) | 7,45M | 5,93M | 6,89M | -965k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: 66k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (98%) | Pesado demais (432%) | 7,34M | 1,18M | 2,71M | -1,52M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -441k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (171%) | Pesado demais (1169%) | 5,17M | 2,85M | 8,65M | -5,80M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,06M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 100: antes disso o monk típico não consegue matar os monstros: eles recebem 15% do dano físico.
- **Burster Spectre** (a partir do level 150): o monk típico não consegue matar os monstros: eles recebem 0% do dano físico.
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, armas e magias de monk (harmony, serene, virtues).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros, fórmulas das magias de monk, regras de harmony e serene.
- tibiamaps.io para os links.
