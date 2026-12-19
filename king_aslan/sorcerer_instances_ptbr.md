# Hunts instanciadas do King Aslan: sorcerer (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um sorcerer solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para sorcerer e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o sorcerer típico aguenta com segurança: 50: 314k (Cyclop Edron); 100: 866k (Ravenous Lava Lurker); 150: 1,78M (Hero Fortress); 200: 2,02M (Hero Fortress); 250: 2,44M (Hero Fortress); 300: 3,07M (Hero Fortress); 400: 3,15M (Hero Fortress); 500: 3,43M (Summer Court); 600: 5,06M (Summer Court); 800: 6,85M (Winter Court); 1000: 7,47M (Winter Court).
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

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um sorcerer típico: magic level 95 no 200, depois mais ou menos um level a cada 25 (100 no 300, 108 no 500, 120 no 1000), o equipamento de mago das estimativas públicas com spellbook, a vida da Roda do Destino, uma dream blossom staff a partir do 80 (energy, 18 de mana por tiro) e nenhum imbuement (como na hunt testada). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP. O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); o Death Echo, novo demais para o Canary, usa o base power do TibiaWiki do mesmo jeito. Sem augments de magia da Roda. Magias de área acertam a puxada toda.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90: cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura vita`) uma vez por segundo; as potions não entram, então são margem extra. Onde um terço ou mais dos monstros te paralisam (asuras, furies e outros), o Perigo usa a pior puxada, mais um monstro chegando e nenhuma cura no meio: paralisado, você não consegue recuar nem sair dos beams. É uma parte da sua vida (no máximo 4 monstros colados em você: um meio box encostado numa parede tem 5, um box de canto 3). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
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

Melhor XP segura: Cyclop Edron (314k). Melhor lucro seguro: Cyclop Edron (48k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (39%) | 314k | 96k | 48k | 48k | 2,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (53%) | 519k | 373k | 47k | 326k | 3,5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (43%) | 349k | 0 | 44k | -44k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (653%) | 1,03M | 636k | 386k | 249k | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (142%) | 612k | 313k | 66k | 248k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (92%) | 596k | 314k | 132k | 182k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (219%) | 243k | 129k | 148k | -20k | 1,1 | Gazer Spectre 100% |

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (866k). Melhor lucro seguro: Stonerefiner (472k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (40%) | 866k | 0 | 108k | -108k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -2k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (26%) | 685k | 492k | 20k | 472k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | 468k | 143k | 31k | 112k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (56%) | 1,20M | 632k | 115k | 517k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (337%) | 1,61M | 998k | 209k | 789k | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (92%) | 937k | 480k | 54k | 425k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (105%) | 594k | 314k | 96k | 218k | 1,1 | Gazer Spectre 100% |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,78M). Melhor lucro seguro: Hero Fortress (839k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (40%) | 1,78M | 938k | 98k | 839k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (28%) | 946k | 0 | 86k | -86k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (18%) | 887k | 637k | 24k | 613k | 3,3 | Stonerefiner 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (40%) | 728k | 321k | 69k | 252k | 3,4 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (64%) | 1,02M | 523k | 54k | 469k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (70%) | 738k | 390k | 77k | 313k | 1,1 | Gazer Spectre 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (187%) | 1,50M | 809k | 208k | 600k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (98%) | 1,34M | 1,00M | 162k | 841k | 3,1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (253%) | 969k | 292k | 314k | -22k | 2,7 | Burster Spectre 100% |

## Levels 200–250

Melhor XP segura: Hero Fortress (2,02M). Melhor lucro seguro: Hero Fortress (977k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (31%) | 2,02M | 1,07M | 90k | 977k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (29%) | 986k | 481k | 105k | 376k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (14%) | 960k | 690k | 36k | 654k | 3,5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (21%) | 806k | 0 | 61k | -61k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (75%) | 1,51M | 1,13M | 146k | 984k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (48%) | 1,15M | 588k | 47k | 540k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (54%) | 834k | 441k | 67k | 374k | 1,1 | Gazer Spectre 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (131%) | 1,71M | 924k | 188k | 736k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (194%) | 1,14M | 344k | 259k | 84k | 2,7 | Burster Spectre 100% |

## Levels 250–300

Melhor XP segura: Hero Fortress (2,44M). Melhor lucro seguro: Iksupan (1,59M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (25%) | 2,44M | 1,29M | 102k | 1,19M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | 2,17M | 1,69M | 127k | 1,57M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 1,59M/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (40%) | 1,32M | 675k | 51k | 623k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (23%) | 1,28M | 622k | 87k | 535k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (11%) | 1,17M | 839k | 29k | 810k | 3,5 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (72%) | 2,26M | 1,12M | 193k | 927k | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (62%) | 1,93M | 1,44M | 171k | 1,27M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (62%) | 1,30M | 438k | 108k | 330k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (65%) | 989k | 474k | 105k | 369k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (68%) | 424k | 254k | 272k | -18k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 38% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (305%) | 4,61M | 1,84M | 723k | 1,12M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (115%) | 2,79M | 1,38M | 264k | 1,12M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (104%) | 2,52M | 1,54M | 192k | 1,34M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (117%) | 2,09M | 869k | 155k | 715k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (156%) | 1,81M | 913k | 495k | 419k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: 449k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (165%) | 1,24M | 789k | 118k | 670k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (150%) | 1,05M | 469k | 142k | 327k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (126%) | 892k | 580k | 85k | 495k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (110%) | 873k | 402k | 107k | 295k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Melhor XP segura: Hero Fortress (3,07M). Melhor lucro seguro: Iksupan (2,01M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (21%) | 3,07M | 1,62M | 123k | 1,50M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (30%) | 2,78M | 2,16M | 154k | 2,01M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (33%) | 1,56M | 799k | 58k | 741k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19%; mais lucro com puxadas de até 6: 767k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (19%) | 1,52M | 741k | 98k | 643k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (37%) | 1,42M | 752k | 94k | 658k | 1,1 | Gazer Spectre 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (61%) | 2,99M | 1,48M | 239k | 1,24M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (52%) | 2,55M | 1,91M | 211k | 1,70M | 3,1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (65%) | 2,52M | 1,21M | 295k | 916k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (52%) | 1,79M | 603k | 138k | 465k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (57%) | 607k | 363k | 341k | 22k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 38% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (256%) | 6,05M | 2,41M | 868k | 1,55M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (95%) | 3,76M | 1,86M | 331k | 1,53M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (87%) | 3,42M | 2,08M | 241k | 1,84M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (99%) | 2,82M | 1,17M | 195k | 979k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (130%) | 2,43M | 1,23M | 589k | 638k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (139%) | 1,67M | 1,07M | 153k | 915k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (125%) | 1,44M | 646k | 180k | 465k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (106%) | 1,22M | 792k | 107k | 685k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (91%) | 1,19M | 549k | 135k | 414k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Melhor XP segura: Hero Fortress (3,09M). Melhor lucro seguro: Iksupan (2,03M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (18%) | 3,09M | 1,63M | 122k | 1,51M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (26%) | 2,77M | 2,15M | 152k | 2,00M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 2,03M/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (29%) | 1,54M | 791k | 32k | 759k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (17%) | 1,54M | 750k | 138k | 612k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; mais lucro com puxadas de até 2: 647k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (62%) | 3,70M | 1,84M | 257k | 1,58M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (73%) | 3,55M | 2,16M | 234k | 1,92M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (73%) | 3,00M | 1,62M | 263k | 1,36M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (45%) | 2,72M | 2,04M | 210k | 1,83M | 3,1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (55%) | 2,63M | 1,26M | 288k | 972k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (45%) | 1,86M | 628k | 134k | 494k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (44%) | 486k | 291k | 268k | 23k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (220%) | 6,36M | 2,54M | 859k | 1,68M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (81%) | 3,91M | 1,93M | 321k | 1,61M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (86%) | 2,90M | 1,21M | 191k | 1,02M | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (111%) | 2,54M | 1,28M | 565k | 718k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (88%) | 1,83M | 841k | 192k | 649k | 2,4 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (120%) | 1,78M | 1,14M | 153k | 986k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (106%) | 1,50M | 671k | 174k | 497k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (92%) | 1,29M | 838k | 105k | 733k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Melhor XP segura: Hero Fortress (3,15M). Melhor lucro seguro: Iksupan (2,11M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 1,16M | 701k | 96k | 605k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (72%) | 4,09M | 1,95M | 264k | 1,69M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (70%) | 4,07M | 2,02M | 313k | 1,70M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (53%) | 3,85M | 1,91M | 249k | 1,66M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (72%) | 3,80M | 1,91M | 237k | 1,67M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (63%) | 3,69M | 2,24M | 227k | 2,02M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (78%) | 3,56M | 1,48M | 203k | 1,28M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (63%) | 3,20M | 1,73M | 260k | 1,47M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (80%) | 1,83M | 1,06M | 171k | 884k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (49%) | 1,54M | 1,05M | 174k | 879k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (70%) | 1,45M | 810k | 142k | 668k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (68%) | 1,22M | 800k | 145k | 654k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (61%) | 307k | 185k | 105k | 81k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (112%) | 2,93M | 1,80M | 315k | 1,49M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (124%) | 2,90M | 1,72M | 297k | 1,42M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (154%) | 2,47M | 1,49M | 294k | 1,20M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (150%) | 2,41M | 1,38M | 682k | 697k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Hero Fortress (3,29M). Melhor lucro seguro: Iksupan (2,30M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 1,22M | 736k | 94k | 643k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (72%) | 5,75M | 3,56M | 222k | 3,33M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (62%) | 4,26M | 2,11M | 307k | 1,80M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (63%) | 4,25M | 2,03M | 258k | 1,77M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (46%) | 3,99M | 1,98M | 244k | 1,74M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (63%) | 3,95M | 1,98M | 232k | 1,75M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (56%) | 3,83M | 2,33M | 222k | 2,11M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (70%) | 3,77M | 1,57M | 201k | 1,37M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (70%) | 1,90M | 1,09M | 166k | 928k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (44%) | 1,60M | 1,09M | 170k | 925k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (62%) | 1,51M | 842k | 138k | 704k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (60%) | 1,27M | 833k | 141k | 692k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (54%) | 308k | 186k | 101k | 85k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (99%) | 3,04M | 1,87M | 306k | 1,56M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (110%) | 3,00M | 1,78M | 289k | 1,49M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (138%) | 2,58M | 1,56M | 287k | 1,27M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (133%) | 2,53M | 1,44M | 649k | 794k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Summer Court (3,43M). Melhor lucro seguro: Iksupan (2,38M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 2,25M | 1,36M | 190k | 1,17M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 1,67M | 1,14M | 166k | 971k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (67%) | 5,94M | 3,67M | 258k | 3,41M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (66%) | 4,60M | 2,31M | 245k | 2,06M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (56%) | 4,43M | 2,11M | 252k | 1,86M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (55%) | 4,36M | 2,16M | 297k | 1,86M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (49%) | 4,00M | 2,43M | 217k | 2,22M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (63%) | 3,82M | 1,59M | 195k | 1,40M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (49%) | 3,44M | 1,85M | 246k | 1,61M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (62%) | 1,96M | 1,13M | 161k | 969k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (55%) | 1,57M | 876k | 135k | 741k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (53%) | 1,32M | 866k | 138k | 728k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (47%) | 308k | 186k | 97k | 89k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (89%) | 3,16M | 1,94M | 298k | 1,65M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (98%) | 3,10M | 1,84M | 280k | 1,56M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (125%) | 2,67M | 1,61M | 279k | 1,33M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (119%) | 2,63M | 1,50M | 611k | 892k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Summer Court (4,23M). Melhor lucro seguro: Iksupan (2,39M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (38%) | 4,23M | 2,10M | 231k | 1,87M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (37%) | 3,96M | 1,33M | 254k | 1,08M | 2,0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 2,36M | 1,42M | 188k | 1,23M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 1,71M | 1,17M | 161k | 1,01M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (60%) | 6,31M | 3,90M | 250k | 3,65M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (60%) | 4,79M | 2,40M | 240k | 2,16M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (52%) | 4,71M | 2,87M | 227k | 2,64M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | 4,57M | 2,18M | 247k | 1,93M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (49%) | 4,51M | 2,23M | 290k | 1,94M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (80%) | 3,27M | 2,01M | 291k | 1,72M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (56%) | 2,05M | 1,18M | 158k | 1,02M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | 1,62M | 904k | 131k | 773k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (47%) | 1,37M | 895k | 133k | 761k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (42%) | 309k | 186k | 94k | 92k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (118%) | 3,30M | 1,89M | 777k | 1,11M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (89%) | 3,19M | 1,89M | 272k | 1,62M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (114%) | 2,77M | 1,67M | 273k | 1,40M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Summer Court (5,06M). Melhor lucro seguro: Iksupan (2,43M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 5,06M | 2,51M | 283k | 2,23M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 4,25M | 2,59M | 208k | 2,38M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (33%) | 2,43M | 1,47M | 185k | 1,28M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 1,75M | 1,20M | 157k | 1,04M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 309k | 186k | 91k | 95k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (55%) | 6,63M | 4,10M | 246k | 3,86M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 5,29M | 2,52M | 253k | 2,27M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (54%) | 4,89M | 2,45M | 235k | 2,22M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (44%) | 4,69M | 2,32M | 286k | 2,04M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (53%) | 4,09M | 1,70M | 189k | 1,51M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (73%) | 3,40M | 2,09M | 287k | 1,80M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (51%) | 2,10M | 1,21M | 154k | 1,06M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (45%) | 1,67M | 930k | 128k | 802k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (43%) | 1,41M | 921k | 130k | 791k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (108%) | 3,42M | 1,95M | 751k | 1,20M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (81%) | 3,27M | 1,94M | 267k | 1,68M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (105%) | 2,86M | 1,73M | 269k | 1,46M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Summer Court (5,10M). Melhor lucro seguro: Prison -3 (2,48M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (35%) | 5,10M | 2,53M | 276k | 2,25M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 4,74M | 2,35M | 279k | 2,07M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (36%) | 4,41M | 2,68M | 205k | 2,48M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 2,65M | 1,81M | 269k | 1,54M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (31%) | 2,50M | 1,51M | 182k | 1,33M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 1,45M | 948k | 128k | 819k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 309k | 186k | 89k | 97k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 6,63M | 4,10M | 239k | 3,86M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | 5,48M | 2,75M | 244k | 2,51M | 4,3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (51%) | 5,45M | 2,60M | 250k | 2,35M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (49%) | 4,22M | 1,76M | 185k | 1,57M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (67%) | 3,50M | 2,15M | 282k | 1,87M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (74%) | 3,36M | 1,99M | 261k | 1,73M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (47%) | 2,16M | 1,24M | 151k | 1,09M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (41%) | 1,74M | 968k | 127k | 841k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (99%) | 3,52M | 2,01M | 719k | 1,29M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (97%) | 2,94M | 1,78M | 265k | 1,51M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Summer Court (5,28M). Melhor lucro seguro: Were Hyenas (3,07M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (33%) | 5,28M | 2,62M | 274k | 2,35M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (39%) | 5,24M | 3,24M | 176k | 3,07M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 5,19M | 3,16M | 215k | 2,95M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (37%) | 4,97M | 2,46M | 276k | 2,18M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 4,94M | 2,36M | 234k | 2,12M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,62M | 2,32M | 210k | 2,11M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (30%) | 4,31M | 1,45M | 242k | 1,21M | 2,0 | Sphinx 56%, Crypt Warden 44% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 2,74M | 1,87M | 264k | 1,60M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 2,74M | 1,65M | 178k | 1,47M | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 1,75M | 978k | 121k | 856k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (36%) | 1,50M | 980k | 125k | 855k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 310k | 187k | 86k | 100k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (62%) | 3,59M | 2,21M | 273k | 1,93M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (69%) | 3,43M | 2,04M | 254k | 1,78M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (43%) | 2,24M | 1,29M | 148k | 1,14M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (91%) | 3,66M | 2,09M | 688k | 1,41M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (90%) | 3,05M | 1,84M | 260k | 1,58M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Were Hyenas (6,55M). Melhor lucro seguro: Were Hyenas (3,87M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 6,55M | 4,05M | 184k | 3,87M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 5,55M | 1,87M | 267k | 1,61M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 5,55M | 3,38M | 213k | 3,16M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (31%) | 5,44M | 2,70M | 268k | 2,43M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 5,11M | 2,43M | 231k | 2,20M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 5,03M | 2,49M | 269k | 2,22M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 4,68M | 2,35M | 206k | 2,14M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 2,86M | 1,73M | 171k | 1,56M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (32%) | 2,82M | 1,93M | 261k | 1,66M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 2,30M | 1,32M | 145k | 1,18M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (34%) | 1,83M | 1,02M | 121k | 897k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (33%) | 1,54M | 1,01M | 123k | 887k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (30%) | 310k | 187k | 84k | 103k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (57%) | 3,68M | 2,26M | 269k | 1,99M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (64%) | 3,53M | 2,09M | 250k | 1,84M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (85%) | 3,76M | 2,15M | 653k | 1,49M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (84%) | 3,13M | 1,89M | 256k | 1,64M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (6,85M). Melhor lucro seguro: Were Hyenas (3,91M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 6,85M | 3,39M | 331k | 3,06M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 6,67M | 4,13M | 222k | 3,91M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,91M | 2,82M | 237k | 2,58M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 5,90M | 3,59M | 260k | 3,33M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 5,69M | 1,92M | 264k | 1,65M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (207%) | 7,06M | 4,48M | 1,78M | 2,70M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (242%) | 5,53M | 4,40M | 2,43M | 1,97M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (158%) | 5,35M | 3,27M | 1,05M | 2,22M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (222%) | 4,31M | 2,91M | 1,82M | 1,09M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (211%) | 3,86M | 2,12M | 2,34M | -218k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 94k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (171%) | 3,26M | 1,90M | 798k | 1,10M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (180%) | 2,84M | 1,44M | 1,79M | -347k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 25k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (194%) | 1,81M | 1,14M | 864k | 281k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (90%) | 1,74M | 280k | 201k | 80k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (236%) | 1,39M | 739k | 1,20M | -458k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (6,90M). Melhor lucro seguro: Were Hyenas (3,93M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 6,90M | 3,42M | 325k | 3,09M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (37%) | 6,70M | 4,15M | 218k | 3,93M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (39%) | 6,45M | 3,24M | 226k | 3,01M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (37%) | 6,05M | 3,68M | 257k | 3,42M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 6,01M | 2,87M | 233k | 2,63M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (195%) | 7,20M | 4,57M | 1,75M | 2,82M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (228%) | 5,67M | 4,51M | 2,40M | 2,11M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (148%) | 5,48M | 3,35M | 1,02M | 2,33M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (208%) | 4,42M | 2,99M | 1,79M | 1,19M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (198%) | 3,96M | 2,18M | 2,32M | -136k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 145k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (161%) | 3,34M | 1,95M | 776k | 1,17M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (170%) | 2,91M | 1,47M | 1,76M | -281k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 62k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (182%) | 1,87M | 1,18M | 846k | 331k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (84%) | 1,78M | 287k | 197k | 90k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (222%) | 1,42M | 758k | 1,18M | -418k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,22M). Melhor lucro seguro: Were Hyenas (3,91M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 7,22M | 3,57M | 328k | 3,25M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 7,09M | 3,56M | 268k | 3,29M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (35%) | 6,66M | 4,12M | 212k | 3,91M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 6,59M | 2,22M | 311k | 1,91M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 6,20M | 2,96M | 231k | 2,72M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (184%) | 7,38M | 4,69M | 1,75M | 2,94M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (215%) | 5,80M | 4,62M | 2,38M | 2,24M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (140%) | 5,61M | 3,43M | 1,01M | 2,42M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (162%) | 5,13M | 2,99M | 1,33M | 1,66M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (197%) | 4,52M | 3,05M | 1,77M | 1,28M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (187%) | 4,04M | 2,22M | 2,28M | -57k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 197k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (89%) | 3,32M | 536k | 447k | 89k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (160%) | 2,98M | 1,51M | 1,73M | -223k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 98k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (172%) | 1,90M | 1,20M | 818k | 381k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (210%) | 1,45M | 775k | 1,15M | -378k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (7,40M). Melhor lucro seguro: Were Hyenas (4,15M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | 7,40M | 3,67M | 324k | 3,34M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (37%) | 7,16M | 3,59M | 263k | 3,33M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 7,16M | 3,41M | 278k | 3,13M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (32%) | 7,04M | 4,36M | 208k | 4,15M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (79%) | 8,52M | 3,40M | 421k | 2,98M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (174%) | 7,55M | 4,79M | 1,72M | 3,07M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (204%) | 5,93M | 4,72M | 2,34M | 2,37M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (132%) | 5,74M | 3,51M | 979k | 2,53M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (154%) | 5,25M | 3,06M | 1,31M | 1,76M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (186%) | 4,63M | 3,13M | 1,75M | 1,38M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (177%) | 4,17M | 2,29M | 2,28M | 18k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 246k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (84%) | 3,39M | 547k | 417k | 131k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (151%) | 3,05M | 1,55M | 1,71M | -160k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 135k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (163%) | 1,96M | 1,23M | 802k | 432k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (198%) | 1,49M | 795k | 1,14M | -341k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Winter Court (7,47M). Melhor lucro seguro: Were Hyenas (4,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 7,47M | 3,70M | 318k | 3,38M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 7,40M | 3,71M | 262k | 3,45M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (30%) | 7,37M | 4,56M | 202k | 4,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 7,28M | 3,47M | 275k | 3,19M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (75%) | 8,56M | 3,42M | 374k | 3,04M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (80%) | 3,47M | 560k | 391k | 169k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (165%) | 7,71M | 4,90M | 1,70M | 3,20M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (193%) | 6,06M | 4,82M | 2,31M | 2,51M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (125%) | 5,87M | 3,59M | 954k | 2,64M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (146%) | 5,39M | 3,14M | 1,28M | 1,86M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (177%) | 4,74M | 3,20M | 1,73M | 1,48M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (168%) | 4,26M | 2,34M | 2,24M | 102k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 302k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (144%) | 3,12M | 1,58M | 1,67M | -94k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 171k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (154%) | 2,00M | 1,26M | 781k | 483k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (188%) | 1,53M | 813k | 1,11M | -299k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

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
