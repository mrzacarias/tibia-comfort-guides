# Hunts instanciadas do King Aslan: sorcerer (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um sorcerer solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../game_mechanics_ptbr.md#como-os-números-são-feitos), adaptado para sorcerer e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o sorcerer típico aguenta com segurança: 50: nenhuma segura; 100: 937k (Ancient Scarab); 150: 1,02M (Ancient Scarab); 200: 2,02M (Hero Fortress); 250: 2,44M (Hero Fortress); 300: 3,07M (Hero Fortress); 400: 3,15M (Hero Fortress); 500: 3,38M (Hero Fortress); 600: 4,93M (Asura Mirror); 800: 5,41M (Asura Mirror); 1000: 7,37M (Were Hyenas).
- **Perigo:** um sorcerer tem mais ou menos um terço da vida de um knight, mas o `exura vita` cura quase tudo a cada segundo, e o Perigo conta isso. Instâncias que batem forte demais ficam **Difíceis** (a sua vida cai de 40% a 80% na pior rodada, com a cura contada) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O sorcerer testado caçou a instância de Heroes nos levels 214 a 225, onde ela aparece como Segura (uns 25%). O Mana Buffer do 15.25 (um golpe que te mataria gasta mana no lugar, 10 de mana por ponto de dano) é um último socorro; os números não contam com ele.
- **Posicionamento:** os números contam no máximo 4 monstros colados em você (um meio box encostado numa parede tem 5, um box de canto 3). Kitar (andar com a puxada atrás de você) leva menos dano que qualquer box: use onde uma instância aparece como Difícil.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: Death Echo (`exevo mort ora`, a partir do level 120) > Avalanche rune. Abaixo do 120, só Avalanche.
  - Oito ou mais: Hell's Core (`exevo gran mas flam`) primeiro. Os números só dão ele às puxadas de 8 monstros.
  - Um monstro: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. Um Hell's Core logo depois do Death Echo dá dano de death.
  - Cura: `exura` com 90% de vida, `exura gran` com 70%, `exura vita` com 40%, strong health potion com 50%, great mana potion com 70% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**. As Avalanche runes contam como supplies (64 gold cada).
- **Os tiros de staff e wand dão mana desde o 15.25** (uns 32k de mana por hora com uma dream blossom staff), então os supplies de um sorcerer ficam bem abaixo dos de um knight na mesma instância.
- **O Magic Shield (`utamo vita`) não está no macro nem nos números.**
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o guia separa cada kill em luta e andar + lootear. Em oito hunts testadas (levels 216 a 350: sete na instância de Heroes, uma em Were Lions), as lutas reais foram 1,7 vezes mais rápidas que as do modelo perto do level 220 e 2,75 vezes a partir do 300 (linha reta entre os dois, fixo fora disso: equipamento, Wheel e macros somam dano que o modelo não acompanha), e andar + lootear levou só 0,4 segundo por kill (loot em área, instância privada cheia; o modelo conta uns 2,7). Então instâncias com lutas longas (monstros com muita vida) ganham menos que as lutas curtas dos Heroes. Were Lions no 350 fica em 1,01 vez a hunt real (um fator só na kill inteira dava 28% a mais). Kills, XP, loot e supplies por hora seguem isso, até onde o respawn deixa; as oito hunts ficam a até 5% do guia. As lutas do modelo também duram mais por kill que as reais, então ele gastou mais supplies por kill que as hunts (116 gold contra 48 no 216, 94 contra 53 no 302): os supplies caem para 49%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Os números deste guia
Como o modelo funciona: [Mecânicas do jogo](../game_mechanics_ptbr.md#como-os-números-são-feitos). O que este guia acrescenta:

- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um sorcerer típico: magic level 95 no 200, depois mais ou menos um level a cada 25 (100 no 300, 108 no 500, 120 no 1000), o equipamento de mago das estimativas públicas com spellbook, a vida da Roda do Destino, uma dream blossom staff a partir do 80 (energy, 18 de mana por tiro) e nenhum imbuement (como na hunt testada). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP. O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); o Death Echo, novo demais para o Canary, usa o base power do TibiaWiki do mesmo jeito. Sem augments de magia da Roda. Magias de área acertam a puxada toda.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) com 10 monstros (ou quantos os spawns deixam juntar) em você (4 no corpo a corpo, o resto à distância, na mistura de sempre da instância): cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura vita`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida (no máximo 4 monstros colados em você: um meio box encostado numa parede tem 5, um box de canto 3). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- **Contínuo** é o dano que você toma por hora comparado com a sua magia de cura mais forte usada a cada segundo (100%: ela cura sem parar só para acompanhar; acima disso, as potions cobrem o resto). **Leve** é até 75%, **Pesado** até 150%, **Pesado demais** acima: nem a magia e uma potion por segundo dão conta direito.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O sorcerer típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level 214 a uns 218, magic level 83, 9,6 minutos, dezembro de 2026: 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1.643 por hora, **1,83M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki, com 54 pontos de diferença), 82k de supplies e 260k de cura por hora; o loot valeu 98k em preço de NPC (uns 610k por hora; o Hunt Analyser disse 819k com os preços dele). Isso é 1,6 vez o valor nas taxas de drop do Global: itens raros de crown balançam uma amostra de 10 minutos, então o guia mantém o 2× do King Aslan. O modelo antes da calibração, no 216 (meio da hunt) com magic level 83: 640 kills, 698k de Raw XP por hora, 116 gold de supplies por kill (a hunt: 50). Jogada em meio box encostado numa parede, sem imbuements, sem Magic Shield.
- **Hero Fortress de novo**, o mesmo sorcerer logo depois, level ~218 a ~225, 11,8 minutos: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1.762 por hora, **1,96M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 81k de supplies e 298k de cura por hora; o loot valeu 161k em preço de NPC (uns 820k por hora), 2,0 vezes o valor nas taxas de drop do Global. O modelo antes da calibração, no 221: 643 kills, 115 gold de supplies por kill (a hunt: 46). As duas hunts definem o ponto do level 220 do ritmo e o corte nos supplies.
- **Hero Fortress no level 302** (magic level 91), 9 de dezembro, 10,2 minutos, com o macro do próprio sorcerer testado (Death Echo com 1+, Hell's Core com 4+, Avalanche com 2+): 443 kills (Hero 183, Vicious Squire 164, Renegade Knight 59, Vile Grandmaster 35, Lich 2) = 2.610 por hora, **2,90M de Raw XP por hora**, 140k de supplies (53 por kill) e 334k de cura por hora; loot de uns 1,2M por hora em preço de NPC. Com o Great Fire Wave (`exevo gran flam hur`) com 2+ depois do Death Echo, 10 minutos: 2.460 kills e 2,76M de Raw XP por hora, 58 de supplies por kill, então ele fica de fora. O modelo antes da calibração, no 302: 685 kills por hora e 94 gold de supplies por kill. Esta hunt define o ponto do level 300.
- Para comparar, um knight level 235 na mesma instância fez 1.526 kills e 1,70M de Raw XP por hora, com 234k de supplies (o guia de knight).

## Levels 50–100

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Wand of Everblazing (65, fogo) ou Wand of Defiance (65, energia), depois Dream Blossom Staff (80: energia, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) ou Spellbook of Dark Mysteries (80: +3); um robe elemental (50: +8% contra um elemento, −8% contra outro) ou Calopteryx Cape (80: magic level +1, gelo 5%); Batwing Hat (50: magic level +1), depois Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Wand of Voodoo, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, botas elementais.
- **Impacto:** Spellbook of Warding para Spellbook of Dark Mysteries é magic level +2, uns +3,2% de dano de magia no level 80 (magic level 58).

Nenhuma instância é segura para o sorcerer típico no 50; a menos perigosa: Cyclop Edron (44% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (67%) | Leve (19%) | 648k | 332k | 70k | 261k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (55%) | Leve (11%) | 519k | 373k | 47k | 326k | 3,5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Difícil (44%) | Leve (11%) | 358k | 109k | 44k | 65k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (826%) | Pesado demais (174%) | 1,36M | 844k | 496k | 348k | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (105%) | Leve (44%) | 720k | 380k | 137k | 243k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Mortal (153%) | Leve (39%) | 576k | 0 | 146k | -146k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -44k/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (653%) | Pesado (136%) | 469k | 248k | 406k | -158k | 2,2 | Gazer Spectre 100%; mais lucro um grupo por vez: -20k/h |

## Levels 100–150

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Wand of Everblazing (65, fogo) ou Wand of Defiance (65, energia), depois Dream Blossom Staff (80: energia, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) ou Spellbook of Dark Mysteries (80: +3); um robe elemental (50: +8% contra um elemento, −8% contra outro) ou Calopteryx Cape (80: magic level +1, gelo 5%); Batwing Hat (50: magic level +1), depois Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Wand of Voodoo, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, botas elementais.
- **Impacto:** Spellbook of Warding para Spellbook of Dark Mysteries é magic level +2, uns +3,2% de dano de magia no level 80 (magic level 58).

Melhor XP segura: Ancient Scarab (937k). Melhor lucro seguro: Stonerefiner (472k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (37%) | Leve (10%) | 937k | 480k | 54k | 425k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (29%) | Leve (5%) | 685k | 492k | 20k | 472k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | Leve (5%) | 468k | 143k | 31k | 112k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (58%) | Leve (23%) | 1,20M | 632k | 115k | 517k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (78%) | Leve (23%) | 866k | 0 | 108k | -108k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -2k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (439%) | Pesado (99%) | 2,13M | 1,32M | 299k | 1,02M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (339%) | Pesado (83%) | 1,05M | 552k | 238k | 314k | 2,2 | Gazer Spectre 100% |

## Levels 150–200

**Gear**

- **Realista:** Dream Blossom Staff, depois Energized Limb (180: fogo, magic level +1, 2 slots) ou Deepling Ceremonial Dagger (180: gelo, +1); Arcane Ratbook (150: magic level +3, e Death Echo +5% de dano crítico extra) ou Spirit Guide (180: +4, energia 6%); Royal Scale Robe (100: +2, fogo 5%), Furious Frock (130: +2) ou Dream Shroud (180: +3, energia 10%); fique com a Yalahari Mask (+2, 1 slot pro Void; o Gill Gugel também dá +2 mas não tem slot de imbuement); Gill Legs (150: +1) ou Soulful Legs (180: +1, sagrado 8%); Pair of Nightmare Boots (140: +1, energia 6%) ou Makeshift Boots (150: +1, fogo 6%); Foxtail Amulet (100: físico 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), missão The Curse Spreads), Butterfly Ring.
- **Barato:** fique com o gear do 50–120: Dream Blossom Staff, Spellbook of Dark Mysteries, Calopteryx Cape, Yalahari Mask, Oriental Shoes, Butterfly Ring.
- **Impacto:** cada magic level de gear dá uns +1,1% de dano de magia no level 150 (magic level 85); um set inteiro de peças +2 e +3 soma uns +10,5%.

Melhor XP segura: Ancient Scarab (1,02M). Melhor lucro seguro: Stonerefiner (613k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (26%) | Leve (7%) | 1,02M | 523k | 54k | 469k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (40%) | Leve (20%) | 929k | 453k | 117k | 336k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; mais lucro com puxadas de até 2: 362k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (20%) | Leve (3%) | 887k | 637k | 24k | 613k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (16%) | Leve (3%) | 592k | 181k | 22k | 158k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (42%) | Leve (16%) | 1,78M | 938k | 98k | 839k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (55%) | Leve (18%) | 946k | 0 | 86k | -86k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (435%) | Pesado (124%) | 1,82M | 549k | 571k | -21k | 4,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; mais lucro um grupo por vez: -1k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (355%) | Leve (69%) | 1,69M | 914k | 235k | 678k | 3,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (194%) | Leve (46%) | 1,60M | 1,22M | 191k | 1,03M | 4,0 | Werelion 44%, Werelioness 42%, White Lion 14%; mais lucro com puxadas de até 6: 1,05M/h |

## Levels 200–250

**Gear**

- **Realista:** Wand of Destruction (200: energia, 2 slots), Lion Wand (220: gelo, magic level +2), depois Eldritch Wand (250: fogo, +2, magic level de fogo +1) ou Naga Wand (250: energia, +2, magic level de energia +1); um raiment elemental (200: +4, +8% contra um elemento, −8% contra outro), Toga Mortis (220: +4, morte 6%) ou Dawnfire Sherwani (270: +4, fogo 10%); Gnome Helmet (200: +2, 2 slots) ou Galea Mortis (220: +2, morte 6%, 2 slots); Gnome Legs (200: +2, energia 7%) ou Stoic Iks Faulds (250: +2, fogo 6%); Alchemist's Boots (250: +1, físico 2%); Lion Spellbook (220: +4, físico 3%, gelo 7%).
- **Barato:** Energized Limb, Arcane Ratbook, Dream Shroud, Yalahari Mask, Gill Legs, Pair of Nightmare Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** uma armadura +4 sobre uma +2 dá uns +1,7% de dano de magia no level 250 (magic level 98).

Melhor XP segura: Hero Fortress (2,02M). Melhor lucro seguro: Hero Fortress (977k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (32%) | Leve (14%) | 2,02M | 1,07M | 90k | 977k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (19%) | Leve (6%) | 1,15M | 588k | 47k | 540k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (28%) | Leve (16%) | 986k | 481k | 105k | 376k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (14%) | Leve (3%) | 960k | 690k | 36k | 654k | 3,5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (12%) | Leve (2%) | 637k | 194k | 17k | 177k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (43%) | Leve (16%) | 806k | 0 | 61k | -61k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (340%) | Pesado (111%) | 2,11M | 635k | 505k | 130k | 4,1 | Burster Spectre 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (259%) | Leve (60%) | 1,94M | 1,05M | 215k | 833k | 3,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (140%) | Leve (40%) | 1,82M | 1,38M | 177k | 1,21M | 4,0 | Werelion 44%, Werelioness 42%, White Lion 14%; mais lucro com puxadas de até 6: 1,23M/h |

## Levels 250–300

**Gear**

- **Realista:** Wand of Destruction (200: energia, 2 slots), Lion Wand (220: gelo, magic level +2), depois Eldritch Wand (250: fogo, +2, magic level de fogo +1) ou Naga Wand (250: energia, +2, magic level de energia +1); um raiment elemental (200: +4, +8% contra um elemento, −8% contra outro), Toga Mortis (220: +4, morte 6%) ou Dawnfire Sherwani (270: +4, fogo 10%); Gnome Helmet (200: +2, 2 slots) ou Galea Mortis (220: +2, morte 6%, 2 slots); Gnome Legs (200: +2, energia 7%) ou Stoic Iks Faulds (250: +2, fogo 6%); Alchemist's Boots (250: +1, físico 2%); Lion Spellbook (220: +4, físico 3%, gelo 7%).
- **Barato:** Energized Limb, Arcane Ratbook, Dream Shroud, Yalahari Mask, Gill Legs, Pair of Nightmare Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** uma armadura +4 sobre uma +2 dá uns +1,7% de dano de magia no level 250 (magic level 98).

Melhor XP segura: Hero Fortress (2,44M). Melhor lucro seguro: Hero Fortress (1,19M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (26%) | Leve (15%) | 2,44M | 1,29M | 102k | 1,19M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (15%) | Leve (6%) | 1,32M | 675k | 51k | 623k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (23%) | Leve (19%) | 1,28M | 622k | 87k | 535k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (12%) | Leve (3%) | 1,17M | 839k | 29k | 810k | 3,5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (10%) | Leve (2%) | 741k | 226k | 14k | 212k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (46%) | Leve (18%) | 2,17M | 1,69M | 127k | 1,57M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 1,59M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (372%) | Pesado (144%) | 4,61M | 1,84M | 723k | 1,12M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (178%) | Pesado (99%) | 3,88M | 1,92M | 327k | 1,59M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (184%) | Pesado (86%) | 3,50M | 1,18M | 304k | 877k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (175%) | Leve (74%) | 3,20M | 1,95M | 254k | 1,69M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (184%) | Leve (71%) | 3,13M | 1,56M | 261k | 1,29M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (83%) | Leve (45%) | 3,03M | 1,26M | 197k | 1,07M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (168%) | Pesado (82%) | 2,51M | 1,20M | 308k | 895k | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (222%) | Pesado (92%) | 2,22M | 995k | 347k | 648k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (89%) | Leve (51%) | 1,98M | 1,28M | 233k | 1,05M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (352%) | Pesado (134%) | 1,94M | 983k | 580k | 402k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: 449k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (153%) | Leve (59%) | 1,53M | 703k | 184k | 519k | 2,9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (92%) | Leve (36%) | 1,24M | 789k | 118k | 670k | 1,7 | Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (88%) | Leve (57%) | 517k | 309k | 188k | 121k | 3,1 | Spectre 23%, Undead Dragon 22%, Nightmare 19%; recebe só 40% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 300–350

**Gear**

- **Realista:** Falcon Wand (300: energia, magic level +3, fogo 8%) ou Inferniarch Wand (300: +3, magic level de fogo +1); Eldritch Folio (300: +4, magic level de morte +1: um Death Echo natural mais forte) ou Stag Spellbook (350: +5); Arcane Dragon Robe (300: +3, magic level de energia +1, gelo 12%); Falcon Circlet (300: +2, fogo 9%, 2 slots) ou Stag Helmet (350: +2, magic level de fogo +2); Dawnfire Pantaloons (300: +2, físico 3%); Norcferatu Fangstompers (270: +1, morte 3%).
- **Barato:** Eldritch Wand ou Naga Wand, Lion Spellbook, Toga Mortis, Gnome Helmet, Gnome Legs, Alchemist's Boots.
- **Impacto:** Lion Spellbook para Stag Spellbook é magic level +1, uns +0,8% no level 350; Powerful Epiphany (+4) dá uns +3,2%, então gaste antes em imbuements.

Melhor XP segura: Hero Fortress (3,07M). Melhor lucro seguro: Iksupan (2,01M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (22%) | Leve (17%) | 3,07M | 1,62M | 123k | 1,50M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (39%) | Leve (22%) | 2,78M | 2,16M | 154k | 2,01M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (13%) | Leve (7%) | 1,56M | 799k | 58k | 741k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19%; mais lucro com puxadas de até 6: 767k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (19%) | Leve (20%) | 1,52M | 741k | 98k | 643k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | Leve (3%) | 1,35M | 967k | 15k | 952k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (8%) | Leve (3%) | 860k | 262k | 13k | 249k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (69%) | Leve (54%) | 3,98M | 1,66M | 243k | 1,41M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (73%) | Leve (64%) | 2,69M | 1,75M | 295k | 1,45M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (76%) | Leve (45%) | 1,67M | 1,07M | 153k | 915k | 1,7 | Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (73%) | Leve (73%) | 726k | 434k | 242k | 192k | 3,1 | Spectre 23%, Undead Dragon 22%, Nightmare 19%; recebe só 40% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (313%) | Pesado demais (175%) | 6,05M | 2,41M | 868k | 1,55M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (148%) | Pesado (123%) | 5,17M | 2,56M | 408k | 2,15M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (154%) | Pesado (107%) | 4,70M | 1,59M | 384k | 1,20M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (146%) | Pesado (92%) | 4,30M | 2,62M | 318k | 2,30M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (154%) | Pesado (88%) | 4,19M | 2,08M | 325k | 1,76M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (141%) | Pesado (103%) | 3,37M | 1,62M | 386k | 1,23M | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (186%) | Pesado (117%) | 3,01M | 1,35M | 413k | 935k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (295%) | Pesado demais (168%) | 2,61M | 1,32M | 701k | 620k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro com puxadas de até 2: 651k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (127%) | Leve (75%) | 2,08M | 957k | 233k | 724k | 2,9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

**Gear**

- **Realista:** Falcon Wand (300: energia, magic level +3, fogo 8%) ou Inferniarch Wand (300: +3, magic level de fogo +1); Eldritch Folio (300: +4, magic level de morte +1: um Death Echo natural mais forte) ou Stag Spellbook (350: +5); Arcane Dragon Robe (300: +3, magic level de energia +1, gelo 12%); Falcon Circlet (300: +2, fogo 9%, 2 slots) ou Stag Helmet (350: +2, magic level de fogo +2); Dawnfire Pantaloons (300: +2, físico 3%); Norcferatu Fangstompers (270: +1, morte 3%).
- **Barato:** Eldritch Wand ou Naga Wand, Lion Spellbook, Toga Mortis, Gnome Helmet, Gnome Legs, Alchemist's Boots.
- **Impacto:** Lion Spellbook para Stag Spellbook é magic level +1, uns +0,8% no level 350; Powerful Epiphany (+4) dá uns +3,2%, então gaste antes em imbuements.

Melhor XP segura: Hero Fortress (3,09M). Melhor lucro seguro: Iksupan (2,03M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (19%) | Leve (16%) | 3,09M | 1,63M | 122k | 1,51M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | Leve (20%) | 2,77M | 2,15M | 152k | 2,00M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 2,03M/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (11%) | Leve (7%) | 1,54M | 791k | 32k | 759k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (17%) | Leve (19%) | 1,54M | 750k | 138k | 612k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; mais lucro com puxadas de até 2: 647k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | Leve (3%) | 1,36M | 977k | 20k | 957k | 3,3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (58%) | Leve (54%) | 4,23M | 1,76M | 241k | 1,52M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (78%) | Leve (55%) | 3,17M | 2,41M | 248k | 2,16M | 4,0 | Werelion 44%, Werelioness 42%, White Lion 14%; mais lucro com puxadas de até 6: 2,21M/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (62%) | Leve (62%) | 2,79M | 1,81M | 291k | 1,52M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (65%) | Leve (45%) | 1,78M | 1,14M | 153k | 986k | 1,7 | Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (62%) | Leve (71%) | 768k | 459k | 236k | 223k | 3,1 | Spectre 23%, Undead Dragon 22%, Nightmare 19%; recebe só 40% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (269%) | Pesado demais (172%) | 6,36M | 2,54M | 859k | 1,68M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (127%) | Pesado (119%) | 5,35M | 2,65M | 397k | 2,25M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (131%) | Pesado (104%) | 4,87M | 1,64M | 375k | 1,27M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (125%) | Pesado (89%) | 4,47M | 2,72M | 310k | 2,41M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (132%) | Pesado (84%) | 4,27M | 2,12M | 315k | 1,81M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (120%) | Pesado (99%) | 3,47M | 1,66M | 377k | 1,29M | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (160%) | Pesado (113%) | 3,11M | 1,40M | 388k | 1,01M | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro com puxadas de até 6: 1,03M/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (254%) | Pesado demais (163%) | 2,73M | 1,38M | 677k | 703k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro com puxadas de até 2: 726k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (109%) | Leve (72%) | 2,15M | 988k | 226k | 762k | 2,9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 400–450

**Gear**

- **Realista:** Soultainter (400: morte, magic level +4, morte 12%) ou Crypt Bile (450: +4); Arcanomancer Folio (400: +5, magic level de fogo e energia +1); Soulmantle (400: +4, físico 4%, 2 slots); Arcanomancer Regalia (400: +3, físico 3%, terra 7%); Soulshanks (400: +3, morte 10%); Sanguine Boots (500: +2, magic level de morte +1, físico 2%, gelo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Hero Fortress (3,15M). Melhor lucro seguro: Iksupan (2,11M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (17%) | Leve (15%) | 3,15M | 1,66M | 117k | 1,54M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (50%) | Leve (51%) | 4,27M | 1,78M | 233k | 1,54M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (80%) | Pesado (77%) | 3,44M | 1,82M | 317k | 1,50M | 2,2 | Gazer Spectre 100% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (68%) | Leve (52%) | 3,24M | 2,46M | 192k | 2,27M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (53%) | Leve (60%) | 2,91M | 1,89M | 285k | 1,61M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (124%) | Pesado (95%) | 5,47M | 2,75M | 321k | 2,43M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (133%) | Pesado (88%) | 5,42M | 2,58M | 331k | 2,25M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (186%) | Pesado (126%) | 4,23M | 2,51M | 482k | 2,03M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (231%) | Pesado (150%) | 4,19M | 2,41M | 633k | 1,78M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (172%) | Pesado (127%) | 3,83M | 2,14M | 448k | 1,69M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (210%) | Pesado (147%) | 3,52M | 2,31M | 602k | 1,71M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (217%) | Pesado demais (191%) | 3,28M | 1,87M | 964k | 910k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (178%) | Pesado (116%) | 3,20M | 1,97M | 345k | 1,62M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (107%) | Pesado (108%) | 3,16M | 1,91M | 350k | 1,56M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (177%) | Pesado (110%) | 3,01M | 2,05M | 406k | 1,65M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 1,67M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (125%) | Leve (67%) | 2,41M | 1,46M | 224k | 1,23M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (176%) | Leve (73%) | 834k | 502k | 178k | 325k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realista:** Soultainter (400: morte, magic level +4, morte 12%) ou Crypt Bile (450: +4); Arcanomancer Folio (400: +5, magic level de fogo e energia +1); Soulmantle (400: +4, físico 4%, 2 slots); Arcanomancer Regalia (400: +3, físico 3%, terra 7%); Soulshanks (400: +3, morte 10%); Sanguine Boots (500: +2, magic level de morte +1, físico 2%, gelo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Hero Fortress (3,29M). Melhor lucro seguro: Iksupan (2,30M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (15%) | Leve (15%) | 3,29M | 1,74M | 116k | 1,62M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (26%) | Leve (20%) | 3,13M | 2,44M | 143k | 2,30M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (45%) | Leve (50%) | 4,49M | 1,87M | 231k | 1,64M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (70%) | Leve (72%) | 3,44M | 1,82M | 305k | 1,51M | 2,2 | Gazer Spectre 100% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (60%) | Leve (50%) | 3,36M | 2,55M | 186k | 2,37M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (110%) | Pesado (93%) | 5,71M | 2,86M | 315k | 2,55M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (117%) | Pesado (85%) | 5,58M | 2,66M | 324k | 2,33M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (165%) | Pesado (122%) | 4,36M | 2,59M | 440k | 2,15M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (205%) | Pesado (145%) | 4,34M | 2,50M | 598k | 1,90M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (153%) | Pesado (123%) | 3,97M | 2,21M | 410k | 1,80M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (186%) | Pesado (142%) | 3,64M | 2,38M | 559k | 1,82M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (193%) | Pesado demais (186%) | 3,42M | 1,96M | 930k | 1,03M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (158%) | Pesado (112%) | 3,30M | 2,03M | 335k | 1,69M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (94%) | Pesado (105%) | 3,28M | 1,98M | 342k | 1,64M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (157%) | Pesado (107%) | 3,12M | 2,13M | 397k | 1,73M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 1,76M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (111%) | Leve (66%) | 2,52M | 1,52M | 220k | 1,30M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (157%) | Leve (71%) | 841k | 507k | 171k | 336k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realista:** Soultainter (400: morte, magic level +4, morte 12%) ou Crypt Bile (450: +4); Arcanomancer Folio (400: +5, magic level de fogo e energia +1); Soulmantle (400: +4, físico 4%, 2 slots); Arcanomancer Regalia (400: +3, físico 3%, terra 7%); Soulshanks (400: +3, morte 10%); Sanguine Boots (500: +2, magic level de morte +1, físico 2%, gelo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Hero Fortress (3,38M). Melhor lucro seguro: Iksupan (2,38M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | Leve (14%) | 3,38M | 1,78M | 112k | 1,67M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (24%) | Leve (19%) | 3,24M | 2,52M | 139k | 2,38M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (41%) | Leve (48%) | 4,64M | 1,93M | 225k | 1,71M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (62%) | Leve (72%) | 3,68M | 1,95M | 305k | 1,64M | 2,2 | Gazer Spectre 100% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (53%) | Leve (48%) | 3,45M | 2,62M | 228k | 2,39M | 4,0 | Werelion 44%, Werelioness 42%, White Lion 14%; mais lucro com puxadas de até 6: 2,44M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (98%) | Pesado (90%) | 5,86M | 2,94M | 307k | 2,63M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (105%) | Pesado (83%) | 5,80M | 2,76M | 318k | 2,45M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (148%) | Pesado (118%) | 4,49M | 2,66M | 398k | 2,27M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (184%) | Pesado (141%) | 4,49M | 2,58M | 563k | 2,02M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (137%) | Pesado (120%) | 4,10M | 2,29M | 392k | 1,90M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (167%) | Pesado (139%) | 3,78M | 2,47M | 521k | 1,95M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (173%) | Pesado demais (180%) | 3,55M | 2,03M | 890k | 1,14M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (142%) | Pesado (110%) | 3,43M | 2,11M | 328k | 1,78M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (84%) | Pesado (102%) | 3,39M | 2,05M | 334k | 1,72M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (141%) | Pesado (104%) | 3,23M | 2,20M | 389k | 1,82M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 1,84M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (99%) | Leve (64%) | 2,61M | 1,58M | 217k | 1,36M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (140%) | Leve (69%) | 848k | 511k | 165k | 346k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realista:** Soultainter (400: morte, magic level +4, morte 12%) ou Crypt Bile (450: +4); Arcanomancer Folio (400: +5, magic level de fogo e energia +1); Soulmantle (400: +4, físico 4%, 2 slots); Arcanomancer Regalia (400: +3, físico 3%, terra 7%); Soulshanks (400: +3, morte 10%); Sanguine Boots (500: +2, magic level de morte +1, físico 2%, gelo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Wand, Eldritch Folio, Arcane Dragon Robe, Falcon Circlet, Dawnfire Pantaloons, Norcferatu Fangstompers.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Asura Mirror (4,69M). Melhor lucro seguro: Iksupan (2,39M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (37%) | Leve (46%) | 4,69M | 1,95M | 218k | 1,74M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (73%) | Leve (68%) | 6,31M | 3,90M | 250k | 3,65M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (79%) | Pesado (106%) | 6,09M | 3,02M | 361k | 2,66M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (77%) | Pesado (78%) | 5,14M | 3,13M | 282k | 2,85M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (74%) | Pesado (89%) | 4,03M | 1,93M | 347k | 1,58M | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (76%) | Pesado (99%) | 3,52M | 2,12M | 327k | 1,80M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (89%) | Pesado (88%) | 6,07M | 3,05M | 301k | 2,75M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (95%) | Pesado (81%) | 5,97M | 2,85M | 311k | 2,54M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (134%) | Pesado (114%) | 4,64M | 2,75M | 380k | 2,37M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (167%) | Pesado (138%) | 4,64M | 2,67M | 528k | 2,15M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (124%) | Pesado (116%) | 4,23M | 2,36M | 383k | 1,98M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (152%) | Pesado (135%) | 3,90M | 2,55M | 480k | 2,07M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (157%) | Pesado demais (175%) | 3,68M | 2,10M | 850k | 1,25M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (128%) | Pesado (106%) | 3,54M | 2,18M | 321k | 1,86M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (128%) | Pesado (101%) | 3,33M | 2,27M | 380k | 1,89M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 1,92M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (89%) | Leve (62%) | 2,73M | 1,65M | 215k | 1,43M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (127%) | Leve (67%) | 855k | 516k | 159k | 356k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Sanguine Coil (600: fogo, magic level +4, magic level de fogo e energia +1) com Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (4,93M). Melhor lucro seguro: Iksupan (2,43M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (66%) | Leve (69%) | 6,63M | 4,10M | 246k | 3,86M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (72%) | Pesado (102%) | 6,17M | 3,05M | 353k | 2,70M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (74%) | Pesado (91%) | 5,74M | 1,94M | 339k | 1,60M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (71%) | Pesado (77%) | 5,30M | 3,23M | 278k | 2,95M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (75%) | Leve (74%) | 5,06M | 2,51M | 283k | 2,23M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (69%) | Pesado (97%) | 3,62M | 2,19M | 322k | 1,86M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (81%) | Pesado (86%) | 6,22M | 3,12M | 296k | 2,83M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (87%) | Pesado (79%) | 6,10M | 2,91M | 306k | 2,60M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (123%) | Pesado (112%) | 4,77M | 2,83M | 373k | 2,46M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (153%) | Pesado (135%) | 4,77M | 2,75M | 501k | 2,24M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (113%) | Pesado (115%) | 4,35M | 2,43M | 377k | 2,05M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (139%) | Pesado (133%) | 4,00M | 2,62M | 450k | 2,17M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (144%) | Pesado demais (173%) | 3,81M | 2,18M | 828k | 1,35M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (117%) | Pesado (105%) | 3,68M | 2,27M | 318k | 1,95M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (117%) | Pesado (99%) | 3,41M | 2,33M | 374k | 1,96M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 1,98M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (82%) | Leve (61%) | 2,82M | 1,70M | 212k | 1,49M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (116%) | Leve (65%) | 860k | 518k | 155k | 363k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Sanguine Coil (600: fogo, magic level +4, magic level de fogo e energia +1) com Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,03M). Melhor lucro seguro: Were Lions (2,74M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (61%) | Leve (66%) | 6,63M | 4,10M | 239k | 3,86M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (66%) | Pesado (101%) | 6,37M | 3,15M | 349k | 2,81M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (74%) | Pesado (84%) | 6,35M | 3,19M | 290k | 2,90M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (80%) | Pesado (78%) | 6,26M | 2,98M | 302k | 2,68M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (68%) | Pesado (89%) | 5,84M | 1,97M | 333k | 1,64M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (65%) | Pesado (76%) | 5,45M | 3,32M | 274k | 3,05M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (69%) | Leve (71%) | 5,10M | 2,53M | 276k | 2,25M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (63%) | Pesado (96%) | 3,73M | 2,25M | 319k | 1,94M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (75%) | Leve (60%) | 2,89M | 1,75M | 209k | 1,54M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (141%) | Pesado (133%) | 4,90M | 2,82M | 478k | 2,35M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (113%) | Pesado (110%) | 4,89M | 2,90M | 366k | 2,53M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (104%) | Pesado (113%) | 4,47M | 2,49M | 372k | 2,12M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (128%) | Pesado (130%) | 4,09M | 2,68M | 417k | 2,26M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (133%) | Pesado demais (169%) | 3,91M | 2,23M | 795k | 1,44M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (108%) | Pesado (104%) | 3,78M | 2,33M | 313k | 2,01M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (108%) | Pesado (97%) | 3,50M | 2,39M | 369k | 2,02M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 2,05M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (107%) | Leve (64%) | 865k | 521k | 151k | 370k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Sanguine Coil (600: fogo, magic level +4, magic level de fogo e energia +1) com Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,07M). Melhor lucro seguro: Were Lions (2,76M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | Leve (62%) | 6,63M | 4,10M | 232k | 3,87M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (68%) | Pesado (82%) | 6,56M | 3,29M | 286k | 3,01M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (61%) | Pesado (98%) | 6,49M | 3,21M | 341k | 2,87M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (73%) | Pesado (76%) | 6,46M | 3,08M | 297k | 2,78M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (63%) | Pesado (88%) | 6,09M | 2,05M | 329k | 1,73M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (60%) | Leve (73%) | 5,59M | 3,40M | 268k | 3,14M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (63%) | Leve (70%) | 5,28M | 2,62M | 274k | 2,35M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (58%) | Pesado (94%) | 3,85M | 2,32M | 313k | 2,01M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (69%) | Leve (59%) | 3,02M | 1,82M | 207k | 1,62M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (131%) | Pesado (130%) | 5,07M | 2,92M | 445k | 2,47M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (105%) | Pesado (107%) | 5,00M | 2,97M | 357k | 2,61M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (96%) | Pesado (109%) | 4,59M | 2,56M | 363k | 2,19M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (118%) | Pesado (126%) | 4,21M | 2,76M | 402k | 2,36M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (123%) | Pesado demais (165%) | 4,05M | 2,31M | 761k | 1,55M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (100%) | Pesado (100%) | 3,87M | 2,38M | 305k | 2,08M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (100%) | Pesado (94%) | 3,61M | 2,46M | 362k | 2,10M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 2,13M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (99%) | Leve (62%) | 872k | 525k | 146k | 379k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Sanguine Coil (600: fogo, magic level +4, magic level de fogo e energia +1) com Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,28M). Melhor lucro seguro: Were Lions (2,82M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (56%) | Pesado (97%) | 6,70M | 3,32M | 337k | 2,98M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (64%) | Pesado (80%) | 6,68M | 3,35M | 281k | 3,07M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (52%) | Leve (60%) | 6,67M | 4,13M | 228k | 3,90M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (68%) | Leve (74%) | 6,58M | 3,14M | 292k | 2,84M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (58%) | Pesado (85%) | 6,13M | 2,07M | 322k | 1,75M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (55%) | Leve (71%) | 5,70M | 3,47M | 263k | 3,21M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (59%) | Leve (69%) | 5,44M | 2,70M | 268k | 2,43M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (54%) | Pesado (92%) | 3,94M | 2,38M | 308k | 2,07M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (64%) | Leve (58%) | 3,08M | 1,86M | 205k | 1,66M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (122%) | Pesado (128%) | 5,20M | 3,00M | 421k | 2,57M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (97%) | Pesado (105%) | 5,12M | 3,03M | 351k | 2,68M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (90%) | Pesado (108%) | 4,71M | 2,63M | 359k | 2,27M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (110%) | Pesado (124%) | 4,32M | 2,83M | 396k | 2,43M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (114%) | Pesado demais (163%) | 4,16M | 2,38M | 732k | 1,64M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (93%) | Pesado (99%) | 3,98M | 2,45M | 301k | 2,15M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (93%) | Pesado (93%) | 3,70M | 2,53M | 357k | 2,17M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 6: 2,20M/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (92%) | Leve (61%) | 877k | 528k | 143k | 386k | 2,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, físico 3%, gelo 8%), com Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Asura Mirror (5,41M). Melhor lucro seguro: Were Lions (2,83M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (52%) | Pesado (95%) | 6,85M | 3,39M | 331k | 3,06M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (59%) | Pesado (78%) | 6,78M | 3,40M | 274k | 3,13M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (64%) | Leve (73%) | 6,73M | 3,21M | 288k | 2,92M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (48%) | Leve (58%) | 6,67M | 4,13M | 222k | 3,91M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (54%) | Pesado (84%) | 6,30M | 2,12M | 320k | 1,80M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (213%) | Pesado demais (309%) | 7,62M | 4,44M | 2,07M | 2,37M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (193%) | Pesado demais (236%) | 7,23M | 4,42M | 1,49M | 2,93M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (243%) | Pesado demais (274%) | 7,06M | 4,48M | 1,78M | 2,70M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (336%) | Pesado demais (368%) | 6,20M | 4,93M | 2,62M | 2,31M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (372%) | Pesado demais (483%) | 5,68M | 3,13M | 3,69M | -565k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 94k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (328%) | Pesado demais (319%) | 5,35M | 3,62M | 2,16M | 1,46M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (354%) | Pesado demais (402%) | 5,16M | 3,26M | 2,93M | 324k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (229%) | Pesado demais (183%) | 4,26M | 687k | 980k | -293k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: 80k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (326%) | Pesado demais (376%) | 4,13M | 2,09M | 2,68M | -583k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 25k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (399%) | Pesado demais (487%) | 3,51M | 1,87M | 3,76M | -1,89M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: -458k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, físico 3%, gelo 8%), com Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Asura Mirror (5,50M). Melhor lucro seguro: Were Lions (2,98M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (55%) | Pesado (78%) | 7,01M | 3,52M | 273k | 3,25M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (49%) | Pesado (92%) | 6,90M | 3,42M | 325k | 3,09M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (60%) | Leve (72%) | 6,89M | 3,28M | 285k | 3,00M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (45%) | Leve (56%) | 6,70M | 4,15M | 218k | 3,93M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (51%) | Pesado (83%) | 6,52M | 2,20M | 315k | 1,88M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (201%) | Pesado demais (303%) | 7,78M | 4,53M | 2,04M | 2,49M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (181%) | Pesado demais (232%) | 7,39M | 4,52M | 1,46M | 3,06M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (229%) | Pesado demais (269%) | 7,20M | 4,57M | 1,75M | 2,82M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (316%) | Pesado demais (362%) | 6,35M | 5,05M | 2,59M | 2,45M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (350%) | Pesado demais (477%) | 5,83M | 3,21M | 3,67M | -459k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 145k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (309%) | Pesado demais (313%) | 5,47M | 3,70M | 2,13M | 1,57M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (333%) | Pesado demais (397%) | 5,30M | 3,34M | 2,91M | 430k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (215%) | Pesado demais (179%) | 4,35M | 701k | 951k | -249k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: 90k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (307%) | Pesado demais (371%) | 4,24M | 2,15M | 2,66M | -509k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 62k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (376%) | Pesado demais (480%) | 3,60M | 1,92M | 3,74M | -1,82M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: -418k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, físico 3%, gelo 8%), com Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Asura Mirror (5,48M). Melhor lucro seguro: Were Lions (3,15M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (46%) | Pesado (93%) | 7,22M | 3,57M | 328k | 3,25M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | Pesado (76%) | 7,09M | 3,56M | 268k | 3,29M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (56%) | Leve (71%) | 7,07M | 3,37M | 283k | 3,09M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (42%) | Leve (53%) | 6,66M | 4,12M | 212k | 3,91M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (48%) | Pesado (81%) | 6,59M | 2,22M | 311k | 1,91M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (189%) | Pesado demais (301%) | 8,04M | 4,69M | 2,05M | 2,64M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (171%) | Pesado demais (228%) | 7,54M | 4,61M | 1,44M | 3,17M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (216%) | Pesado demais (265%) | 7,38M | 4,69M | 1,75M | 2,94M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (298%) | Pesado demais (356%) | 6,49M | 5,16M | 2,58M | 2,59M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (331%) | Pesado demais (472%) | 5,99M | 3,30M | 3,67M | -369k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 197k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (292%) | Pesado demais (309%) | 5,60M | 3,78M | 2,12M | 1,67M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (315%) | Pesado demais (390%) | 5,41M | 3,42M | 2,89M | 525k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (203%) | Pesado demais (177%) | 4,46M | 720k | 941k | -221k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: 101k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (290%) | Pesado demais (364%) | 4,32M | 2,19M | 2,63M | -438k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 98k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (355%) | Pesado demais (473%) | 3,68M | 1,96M | 3,71M | -1,75M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: -378k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, físico 3%, gelo 8%), com Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Were Hyenas (7,04M). Melhor lucro seguro: Were Hyenas (4,15M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | Leve (54%) | 7,04M | 4,36M | 208k | 4,15M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (43%) | Pesado (92%) | 7,40M | 3,67M | 324k | 3,34M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (49%) | Leve (74%) | 7,16M | 3,59M | 263k | 3,33M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (53%) | Leve (69%) | 7,16M | 3,41M | 278k | 3,13M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (45%) | Pesado (78%) | 6,59M | 2,22M | 305k | 1,92M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (179%) | Pesado demais (297%) | 8,23M | 4,79M | 2,02M | 2,77M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (162%) | Pesado demais (225%) | 7,73M | 4,73M | 1,42M | 3,30M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (204%) | Pesado demais (261%) | 7,55M | 4,79M | 1,72M | 3,07M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (283%) | Pesado demais (351%) | 6,63M | 5,28M | 2,55M | 2,73M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (313%) | Pesado demais (465%) | 6,13M | 3,37M | 3,64M | -264k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 246k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (276%) | Pesado demais (304%) | 5,71M | 3,86M | 2,09M | 1,77M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (298%) | Pesado demais (385%) | 5,54M | 3,50M | 2,87M | 629k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (192%) | Pesado demais (175%) | 4,58M | 738k | 921k | -183k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro com puxadas de até 2: 131k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (275%) | Pesado demais (359%) | 4,42M | 2,24M | 2,61M | -364k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 135k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (336%) | Pesado demais (466%) | 3,77M | 2,01M | 3,69M | -1,68M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: -341k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Moonsilver Nimbus Hat (800: magic level +4, físico 3%, gelo 8%), com Sanguine Coil, Arcanomancer Folio, Soulmantle, Arcanomancer Regalia, Soulshanks, Sanguine Boots, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Were Hyenas (7,37M). Melhor lucro seguro: Were Hyenas (4,36M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (37%) | Leve (55%) | 7,37M | 4,56M | 202k | 4,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (41%) | Pesado (89%) | 7,47M | 3,70M | 318k | 3,38M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (46%) | Leve (73%) | 7,40M | 3,71M | 262k | 3,45M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | Leve (68%) | 7,28M | 3,47M | 275k | 3,19M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (42%) | Pesado (78%) | 6,82M | 2,30M | 303k | 1,99M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (170%) | Pesado demais (292%) | 8,41M | 4,90M | 1,99M | 2,91M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (153%) | Pesado demais (220%) | 7,87M | 4,81M | 1,39M | 3,42M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (194%) | Pesado demais (257%) | 7,71M | 4,90M | 1,70M | 3,20M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (269%) | Pesado demais (345%) | 6,78M | 5,39M | 2,52M | 2,87M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (298%) | Pesado demais (457%) | 6,26M | 3,45M | 3,60M | -157k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 302k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (262%) | Pesado demais (299%) | 5,83M | 3,94M | 2,06M | 1,88M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (283%) | Pesado demais (380%) | 5,68M | 3,58M | 2,85M | 735k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (182%) | Pesado demais (172%) | 4,66M | 752k | 892k | -140k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro com puxadas de até 2: 169k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (261%) | Pesado demais (354%) | 4,53M | 2,30M | 2,59M | -290k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 171k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (319%) | Pesado demais (459%) | 3,85M | 2,05M | 3,66M | -1,60M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: -299k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, magias e as mudanças de vocação do 15.25 (Death Echo, stances, wands, Mana Buffer).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros, fórmulas de dano das magias.
- tibiamaps.io para os links.
