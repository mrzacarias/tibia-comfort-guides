# Hunts instanciadas do King Aslan: sorcerer (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um sorcerer solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para sorcerer e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o sorcerer típico aguenta com segurança: 50: 291k (Cyclop Edron); 100: 1,41M (Ravenous Lava Lurker); 150: 2,06M (Hero Fortress); 200: 2,36M (Hero Fortress); 250: 2,40M (Hero Fortress); 300: 2,45M (Hero Fortress); 400: 2,92M (Gazer Spectre); 500: 3,62M (Summer Court); 600: 5,11M (Summer Court); 800: 6,88M (Winter Court); 1000: 7,67M (Cobra Bastion).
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
- **Calibrado com hunts reais:** o modelo matou 2,7 vezes mais devagar que um sorcerer testado nos levels 214 a 225 (magic level 83, duas hunts de Heroes) e 3,8 vezes mais devagar no 302 (magic level 91), com o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia. O guia usa a média das duas, 3,2: kills, XP, loot e supplies por hora são 3,2 vezes os do modelo, até onde o respawn deixa, então os números ficam um pouco altos perto do 220 e baixos perto do 300. As lutas do modelo também duram mais por kill que as reais, então ele gastou mais supplies por kill que as hunts (116 gold contra 48 no 216, 94 contra 53 no 302): os supplies caem para 49%.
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

Melhor XP segura: Cyclop Edron (291k). Melhor lucro seguro: Cyclop Edron (57k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (37%) | 291k | 89k | 32k | 57k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (41%) | 614k | 0 | 71k | -71k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (45%) | 549k | 394k | 46k | 349k | 3,5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (639%) | 1,62M | 1,00M | 590k | 415k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (85%) | 896k | 473k | 186k | 286k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (129%) | 589k | 302k | 60k | 242k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (213%) | 440k | 233k | 260k | -28k | 1,1 | Gazer Spectre 100% |

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,41M). Melhor lucro seguro: Stonerefiner (471k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (38%) | 1,41M | 0 | 170k | -170k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (23%) | 681k | 489k | 18k | 471k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (20%) | 347k | 106k | 21k | 84k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (52%) | 1,56M | 822k | 144k | 678k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (331%) | 2,40M | 1,49M | 305k | 1,18M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (103%) | 1,03M | 545k | 162k | 383k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (86%) | 753k | 386k | 42k | 343k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Melhor XP segura: Hero Fortress (2,06M). Melhor lucro seguro: Hero Fortress (977k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (37%) | 2,06M | 1,09M | 111k | 977k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (27%) | 1,56M | 0 | 137k | -137k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (40%) | 937k | 404k | 87k | 317k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 345k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (17%) | 824k | 592k | 21k | 570k | 3,3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (69%) | 1,27M | 673k | 129k | 543k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (61%) | 847k | 434k | 44k | 390k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (182%) | 2,43M | 1,31M | 331k | 978k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (95%) | 1,98M | 1,48M | 233k | 1,25M | 3,1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (258%) | 1,72M | 519k | 558k | -39k | 2,7 | Burster Spectre 100% |

## Levels 200–250

Melhor XP segura: Hero Fortress (2,36M). Melhor lucro seguro: Hero Fortress (1,14M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (28%) | 2,36M | 1,24M | 102k | 1,14M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (29%) | 1,26M | 614k | 133k | 482k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; mais lucro com puxadas de até 2: 511k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (13%) | 939k | 675k | 35k | 640k | 3,5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (13%) | 579k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (74%) | 2,26M | 1,69M | 213k | 1,48M | 3,1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (53%) | 1,44M | 763k | 112k | 650k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (45%) | 979k | 501k | 40k | 462k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (126%) | 2,77M | 1,49M | 297k | 1,19M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (190%) | 2,01M | 607k | 433k | 174k | 2,7 | Burster Spectre 100% |

## Levels 250–300

Melhor XP segura: Hero Fortress (2,40M). Melhor lucro seguro: Iksupan (1,64M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (23%) | 2,40M | 1,26M | 97k | 1,17M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | 2,23M | 1,73M | 127k | 1,61M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 1,64M/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (23%) | 1,33M | 648k | 89k | 559k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (37%) | 981k | 503k | 38k | 465k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (71%) | 3,04M | 1,51M | 254k | 1,26M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 2,36M | 1,76M | 203k | 1,56M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (61%) | 1,88M | 634k | 154k | 480k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (43%) | 1,54M | 812k | 107k | 705k | 1,1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (66%) | 1,43M | 687k | 153k | 535k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (66%) | 624k | 373k | 392k | -19k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 38% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (300%) | 6,03M | 2,41M | 915k | 1,49M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (111%) | 3,79M | 1,88M | 350k | 1,53M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (102%) | 3,42M | 2,08M | 254k | 1,83M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (155%) | 2,46M | 1,24M | 655k | 589k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor; mais lucro um grupo por vez: 635k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (103%) | 2,04M | 849k | 127k | 722k | 1,8 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (161%) | 1,62M | 1,03M | 152k | 883k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (145%) | 1,52M | 680k | 200k | 480k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (122%) | 1,26M | 822k | 116k | 706k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (106%) | 1,25M | 577k | 150k | 427k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Melhor XP segura: Hero Fortress (2,45M). Melhor lucro seguro: Iksupan (1,65M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (19%) | 2,45M | 1,29M | 95k | 1,20M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (29%) | 2,27M | 1,77M | 123k | 1,64M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (37%) | 1,54M | 812k | 98k | 713k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (20%) | 1,35M | 657k | 85k | 572k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (31%) | 986k | 505k | 36k | 469k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (70%) | 3,68M | 1,83M | 264k | 1,56M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (66%) | 2,69M | 1,29M | 314k | 976k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (51%) | 2,43M | 1,82M | 196k | 1,62M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (52%) | 1,98M | 668k | 151k | 517k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (56%) | 680k | 407k | 375k | 32k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 38% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (252%) | 6,18M | 2,47M | 857k | 1,61M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (92%) | 3,94M | 1,95M | 339k | 1,61M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (84%) | 3,57M | 2,17M | 246k | 1,93M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (96%) | 2,85M | 1,19M | 192k | 993k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (130%) | 2,54M | 1,28M | 599k | 686k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (136%) | 1,68M | 1,07M | 151k | 922k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (121%) | 1,60M | 715k | 195k | 521k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (103%) | 1,32M | 859k | 113k | 746k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (88%) | 1,31M | 603k | 145k | 457k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Melhor XP segura: Hero Fortress (2,61M). Melhor lucro seguro: Iksupan (1,78M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (17%) | 2,61M | 1,38M | 100k | 1,28M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (25%) | 2,42M | 1,88M | 131k | 1,75M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 1,78M/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (32%) | 1,67M | 881k | 98k | 783k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (17%) | 1,42M | 693k | 126k | 567k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; mais lucro com puxadas de até 2: 599k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (78%) | 4,17M | 2,06M | 335k | 1,73M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (59%) | 3,87M | 1,92M | 263k | 1,66M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (71%) | 3,76M | 2,29M | 243k | 2,05M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (70%) | 3,14M | 1,69M | 269k | 1,43M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (55%) | 2,84M | 1,36M | 312k | 1,05M | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (44%) | 2,64M | 1,98M | 199k | 1,78M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (45%) | 2,08M | 701k | 147k | 554k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (75%) | 1,37M | 631k | 142k | 489k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (43%) | 552k | 330k | 299k | 31k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (216%) | 6,57M | 2,62M | 857k | 1,77M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (86%) | 3,49M | 1,45M | 206k | 1,25M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (111%) | 2,70M | 1,37M | 583k | 783k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (118%) | 1,83M | 1,17M | 154k | 1,01M | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (103%) | 1,67M | 750k | 190k | 560k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (89%) | 1,41M | 918k | 111k | 806k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Melhor XP segura: Gazer Spectre (2,92M). Melhor lucro seguro: Iksupan (1,83M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 1,32M | 799k | 106k | 693k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (71%) | 4,42M | 2,11M | 282k | 1,83M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (67%) | 4,33M | 2,14M | 325k | 1,82M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (69%) | 4,04M | 2,03M | 246k | 1,78M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (51%) | 4,01M | 1,99M | 254k | 1,74M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (62%) | 3,90M | 2,37M | 235k | 2,14M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (76%) | 3,57M | 1,49M | 199k | 1,29M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (61%) | 3,32M | 1,79M | 264k | 1,53M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (78%) | 2,08M | 1,20M | 191k | 1,01M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (49%) | 1,72M | 1,17M | 189k | 985k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (70%) | 1,63M | 907k | 156k | 751k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (66%) | 1,37M | 899k | 161k | 738k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (60%) | 355k | 214k | 118k | 96k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (122%) | 3,18M | 1,89M | 321k | 1,57M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (110%) | 3,15M | 1,94M | 332k | 1,61M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (151%) | 2,73M | 1,65M | 318k | 1,33M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (145%) | 2,70M | 1,54M | 721k | 822k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Gazer Spectre (3,09M). Melhor lucro seguro: Iksupan (1,95M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 1,39M | 838k | 103k | 735k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (72%) | 5,12M | 3,17M | 196k | 2,97M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (62%) | 4,58M | 2,18M | 275k | 1,91M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (59%) | 4,51M | 2,23M | 318k | 1,92M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (60%) | 4,19M | 2,11M | 240k | 1,86M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (45%) | 4,14M | 2,06M | 248k | 1,81M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (54%) | 4,03M | 2,46M | 229k | 2,23M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (68%) | 3,76M | 1,56M | 196k | 1,37M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (69%) | 2,16M | 1,24M | 185k | 1,06M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (44%) | 1,79M | 1,22M | 185k | 1,03M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (61%) | 1,69M | 942k | 152k | 790k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (58%) | 1,43M | 935k | 156k | 779k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (52%) | 356k | 214k | 114k | 101k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (108%) | 3,29M | 1,95M | 311k | 1,64M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (97%) | 3,26M | 2,01M | 322k | 1,68M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (135%) | 2,85M | 1,72M | 310k | 1,41M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (128%) | 2,82M | 1,61M | 682k | 930k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Summer Court (3,62M). Melhor lucro seguro: Were Lions (2,02M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 3,62M | 1,80M | 224k | 1,57M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,52M | 1,52M | 208k | 1,32M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 1,85M | 1,26M | 181k | 1,08M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (67%) | 5,24M | 3,25M | 226k | 3,02M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (63%) | 4,81M | 2,41M | 250k | 2,16M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 4,76M | 2,27M | 269k | 2,00M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (52%) | 4,60M | 2,28M | 307k | 1,97M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (48%) | 4,20M | 2,55M | 223k | 2,33M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (61%) | 3,80M | 1,58M | 189k | 1,39M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (61%) | 2,23M | 1,28M | 179k | 1,10M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (54%) | 1,76M | 979k | 148k | 831k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (51%) | 1,48M | 971k | 152k | 819k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (46%) | 356k | 215k | 110k | 105k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (97%) | 3,39M | 2,01M | 301k | 1,71M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (87%) | 3,38M | 2,08M | 313k | 1,77M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (122%) | 2,94M | 1,77M | 301k | 1,47M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (115%) | 2,93M | 1,68M | 639k | 1,04M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Summer Court (4,37M). Melhor lucro seguro: Were Lions (2,06M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 4,37M | 2,17M | 234k | 1,94M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (38%) | 4,24M | 1,43M | 269k | 1,16M | 2,0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 2,63M | 1,59M | 205k | 1,39M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 1,90M | 1,29M | 175k | 1,12M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (60%) | 5,49M | 3,40M | 216k | 3,18M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (57%) | 4,99M | 2,50M | 244k | 2,26M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | 4,90M | 2,33M | 263k | 2,07M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (50%) | 4,86M | 2,96M | 229k | 2,73M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (47%) | 4,75M | 2,35M | 299k | 2,05M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (78%) | 3,49M | 2,14M | 304k | 1,84M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (55%) | 2,32M | 1,34M | 175k | 1,16M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | 1,81M | 1,01M | 143k | 865k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (46%) | 1,53M | 1,00M | 147k | 855k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (41%) | 357k | 215k | 106k | 109k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (114%) | 3,64M | 2,08M | 810k | 1,27M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (87%) | 3,48M | 2,06M | 292k | 1,77M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (111%) | 3,04M | 1,84M | 294k | 1,55M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Summer Court (5,11M). Melhor lucro seguro: Prison -3 (2,49M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 5,11M | 2,54M | 281k | 2,26M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 4,84M | 2,39M | 293k | 2,10M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 4,44M | 2,70M | 212k | 2,49M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 4,33M | 1,46M | 264k | 1,20M | 2,0 | Sphinx 56%, Crypt Warden 44% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 2,82M | 1,92M | 291k | 1,63M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (32%) | 2,72M | 1,64M | 202k | 1,44M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 357k | 215k | 103k | 112k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (55%) | 5,70M | 3,53M | 210k | 3,32M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 5,60M | 2,67M | 266k | 2,40M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | 5,08M | 2,55M | 239k | 2,31M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (71%) | 3,61M | 2,22M | 299k | 1,92M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (80%) | 3,56M | 2,11M | 286k | 1,83M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (54%) | 3,31M | 1,85M | 300k | 1,55M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (50%) | 2,38M | 1,37M | 171k | 1,20M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (41%) | 1,57M | 1,03M | 144k | 887k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (104%) | 3,77M | 2,15M | 780k | 1,37M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (102%) | 3,13M | 1,89M | 289k | 1,61M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Summer Court (5,14M). Melhor lucro seguro: Prison -3 (2,58M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (34%) | 5,14M | 2,55M | 273k | 2,28M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 4,97M | 2,46M | 287k | 2,18M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 4,65M | 2,34M | 219k | 2,12M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (35%) | 4,58M | 2,79M | 209k | 2,58M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (32%) | 4,33M | 1,46M | 257k | 1,20M | 2,0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,92M | 1,76M | 196k | 1,57M | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 2,88M | 1,96M | 287k | 1,68M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 1,93M | 1,08M | 139k | 939k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 1,62M | 1,06M | 141k | 918k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 357k | 215k | 101k | 115k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | 5,76M | 2,74M | 262k | 2,48M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 5,70M | 3,53M | 204k | 3,32M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (66%) | 3,71M | 2,28M | 293k | 1,99M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (73%) | 3,65M | 2,17M | 280k | 1,89M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (45%) | 2,45M | 1,41M | 167k | 1,24M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (96%) | 3,87M | 2,21M | 743k | 1,47M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (94%) | 3,22M | 1,95M | 284k | 1,66M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Summer Court (5,31M). Melhor lucro seguro: Prison -3 (3,01M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (32%) | 5,31M | 2,64M | 271k | 2,36M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 5,30M | 3,22M | 215k | 3,01M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 5,27M | 2,51M | 248k | 2,26M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (35%) | 5,18M | 2,57M | 282k | 2,28M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (36%) | 4,83M | 2,42M | 214k | 2,21M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (39%) | 4,76M | 2,95M | 158k | 2,79M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (30%) | 4,58M | 1,54M | 254k | 1,29M | 2,0 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 3,10M | 1,87M | 189k | 1,68M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (33%) | 2,96M | 2,02M | 281k | 1,74M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 1,95M | 1,09M | 132k | 955k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 1,67M | 1,09M | 138k | 957k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (32%) | 358k | 216k | 97k | 118k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (60%) | 3,80M | 2,34M | 284k | 2,05M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (67%) | 3,73M | 2,21M | 271k | 1,94M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (42%) | 2,53M | 1,46M | 164k | 1,29M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (88%) | 4,02M | 2,30M | 707k | 1,59M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (88%) | 3,33M | 2,01M | 278k | 1,73M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (6,76M). Melhor lucro seguro: Were Hyenas (3,34M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 6,76M | 3,35M | 334k | 3,01M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 5,77M | 1,94M | 274k | 1,67M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 5,65M | 3,49M | 157k | 3,34M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 5,61M | 3,42M | 212k | 3,20M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (30%) | 5,45M | 2,70M | 264k | 2,44M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 5,43M | 2,73M | 223k | 2,50M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 5,42M | 2,58M | 243k | 2,34M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 3,78M | 2,58M | 310k | 2,27M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 3,18M | 1,92M | 185k | 1,73M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 2,60M | 1,50M | 161k | 1,34M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (34%) | 2,03M | 1,13M | 132k | 999k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (32%) | 1,72M | 1,13M | 135k | 992k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (30%) | 358k | 216k | 95k | 121k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (56%) | 3,88M | 2,39M | 279k | 2,11M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (62%) | 3,82M | 2,27M | 267k | 2,00M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (82%) | 4,12M | 2,35M | 668k | 1,68M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (82%) | 3,42M | 2,07M | 273k | 1,79M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (6,88M). Melhor lucro seguro: Were Hyenas (3,35M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (37%) | 6,88M | 3,41M | 327k | 3,08M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 6,33M | 3,18M | 224k | 2,95M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 6,20M | 2,95M | 247k | 2,71M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 5,93M | 3,61M | 258k | 3,35M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 5,89M | 1,99M | 270k | 1,72M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (212%) | 7,72M | 4,90M | 1,97M | 2,93M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (248%) | 6,16M | 4,90M | 2,79M | 2,11M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (162%) | 5,93M | 3,62M | 1,18M | 2,44M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (223%) | 4,86M | 3,29M | 2,06M | 1,23M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (212%) | 4,36M | 2,40M | 2,64M | -237k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 113k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (167%) | 3,68M | 2,15M | 866k | 1,28M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (100%) | 3,58M | 578k | 550k | 28k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: 92k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (178%) | 3,24M | 1,64M | 1,99M | -344k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 55k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (192%) | 2,08M | 1,31M | 966k | 347k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (235%) | 1,60M | 851k | 1,36M | -511k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Nimmersatt's Dragons (6,97M). Melhor lucro seguro: Prison -3 (3,43M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 6,97M | 3,50M | 266k | 3,23M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 6,93M | 3,43M | 321k | 3,11M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 6,29M | 3,00M | 242k | 2,76M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 6,07M | 2,05M | 265k | 1,78M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (36%) | 6,05M | 3,68M | 254k | 3,43M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (200%) | 7,87M | 5,00M | 1,93M | 3,06M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (234%) | 6,32M | 5,02M | 2,76M | 2,27M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (153%) | 6,07M | 3,71M | 1,15M | 2,56M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (210%) | 4,98M | 3,37M | 2,03M | 1,34M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (200%) | 4,47M | 2,46M | 2,61M | -144k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 171k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (157%) | 3,77M | 2,20M | 839k | 1,36M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (94%) | 3,66M | 591k | 516k | 75k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: 104k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (168%) | 3,31M | 1,68M | 1,95M | -269k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 98k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (181%) | 2,14M | 1,35M | 945k | 404k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (221%) | 1,64M | 872k | 1,34M | -466k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,34M). Melhor lucro seguro: Were Hyenas (3,60M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (32%) | 7,34M | 3,63M | 328k | 3,30M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 7,28M | 3,66M | 270k | 3,38M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 7,11M | 3,39M | 248k | 3,14M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 6,95M | 2,34M | 326k | 2,02M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 6,32M | 3,85M | 257k | 3,59M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (188%) | 8,18M | 5,19M | 1,96M | 3,24M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (221%) | 6,52M | 5,18M | 2,75M | 2,43M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (144%) | 6,28M | 3,84M | 1,14M | 2,70M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (198%) | 5,13M | 3,47M | 2,01M | 1,45M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (188%) | 4,59M | 2,53M | 2,58M | -56k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 232k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (148%) | 3,89M | 2,27M | 831k | 1,44M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (89%) | 3,79M | 611k | 504k | 107k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (158%) | 3,41M | 1,73M | 1,93M | -204k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 139k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (170%) | 2,19M | 1,38M | 916k | 463k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (209%) | 1,68M | 894k | 1,31M | -420k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Cobra Bastion (7,55M). Melhor lucro seguro: Were Hyenas (3,78M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 7,55M | 3,60M | 292k | 3,31M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 7,50M | 3,71M | 323k | 3,39M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 7,35M | 3,69M | 265k | 3,42M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (37%) | 6,95M | 2,34M | 319k | 2,02M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (77%) | 8,67M | 3,46M | 400k | 3,06M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (178%) | 8,35M | 5,30M | 1,93M | 3,38M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (209%) | 6,66M | 5,30M | 2,71M | 2,58M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (136%) | 6,42M | 3,93M | 1,11M | 2,81M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (150%) | 5,87M | 3,42M | 1,41M | 2,01M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (188%) | 5,25M | 3,55M | 1,99M | 1,56M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (178%) | 4,73M | 2,60M | 2,57M | 30k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 288k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (84%) | 3,87M | 624k | 469k | 155k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (150%) | 3,49M | 1,77M | 1,90M | -132k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 183k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (161%) | 2,25M | 1,42M | 897k | 520k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (198%) | 1,72M | 917k | 1,29M | -377k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Cobra Bastion (7,67M). Melhor lucro seguro: Were Hyenas (3,93M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (36%) | 7,67M | 3,65M | 289k | 3,37M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | 7,56M | 3,80M | 262k | 3,53M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 7,56M | 3,74M | 317k | 3,42M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 7,16M | 2,41M | 316k | 2,10M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | 8,70M | 3,48M | 356k | 3,12M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (79%) | 3,95M | 638k | 440k | 198k | 1,9 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (169%) | 8,53M | 5,41M | 1,90M | 3,52M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (198%) | 6,80M | 5,41M | 2,67M | 2,74M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (129%) | 6,57M | 4,02M | 1,08M | 2,93M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (143%) | 6,02M | 3,51M | 1,38M | 2,12M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (178%) | 5,37M | 3,63M | 1,96M | 1,67M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (169%) | 4,83M | 2,66M | 2,53M | 125k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 351k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (142%) | 3,57M | 1,81M | 1,87M | -56k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 224k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (153%) | 2,30M | 1,45M | 872k | 580k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (188%) | 1,76M | 938k | 1,27M | -329k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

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
