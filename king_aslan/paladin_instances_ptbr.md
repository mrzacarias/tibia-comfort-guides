# Hunts instanciadas do King Aslan: paladin (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um paladin solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para paladin e calibrado com quatro hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o paladin típico aguenta com segurança: 50: 198k (Cyclop Edron); 100: 611k (Stonerefiner); 150: 1,76M (Hero Fortress); 200: 2,24M (Ravenous Lava Lurker); 250: 2,07M (Iksupan); 300: 3,35M (Asura Mirror); 400: 4,15M (Asura Mirror); 500: 4,57M (Asura Mirror); 600: 5,45M (Winter Court); 800: 7,32M (Winter Court); 1000: 8,24M (Winter Court).
- **Perigo:** um paladin tem mais ou menos dois terços da vida de um knight. Instâncias que batem forte demais ficam **Difíceis** (a pior rodada tira de 40% a 80% da sua vida) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O paladin testado caçou a instância de Heroes mais ou menos nos levels 201 a 227, onde ela aparece como Segura (uns 30%).
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: Divine Barrage (`exori dir san`, a partir do level 70) > Ethereal Barrage (`exori dir moe`, a partir do 60).
  - Seis ou mais: Divine Grenade (`exevo tempo mas san`) primeiro, **só a partir do level 300**. A lista de magias do King Aslan mostra ela no level 1, mas a magia também precisa de um estágio Revelation da Roda do Destino (250 pontos num quadrante, mais ou menos level 300); sem isso ela não sai. O paladin testado nunca soltou ela nos levels 201 a 211.
  - Um monstro: Ethereal Spear (`exori con`).
  - Stance: Sharpshooter (`utori con`) ligada: 32% a mais de distance fighting.
  - Cura: `exura` com 90% de vida, `exura gran` com 80%, `exura gran san` com 50%, strong health potion com 50%, great mana potion com 70% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**. Nas hunts testadas essa escada gastou 37% menos potions por kill que `exura san` com 90% e `exura gran san` com 70%, com a mesma cura: o `exura` é o que mais cura por mana.
  - O Divine Barrage gasta supplies: sem ele a instância de Heroes no 214 dá de 4% (diamond arrows) a 8% (burst arrows) menos Raw XP com mais ou menos o mesmo lucro. Ele fica no macro porque ajuda em outras hunts.
- **Flechas:** um tiro a cada 2 segundos, a hunt inteira (1.800 por hora).
  - Abaixo do level 150: burst arrows. Elas são conjuradas (`exevo con flam`), então não custam gold aqui. O Hunt Analyser ainda dá preço a elas (uns 36k por hora), então os supplies dele mostram mais que este guia.
  - A partir do level 150: diamond arrows, 130 gold cada nos NPCs: 234k por hora no Supplies/h. Elas batem mais forte e acertam 21 quadrados em volta do alvo em vez de 9, então as kills saem mais rápido e você leva menos dano por kill. Na instância de Heroes no 214 elas dão **uns 19% a mais de Raw XP** (1,91M contra 1,61M por hora) com **uns 75k a menos de lucro por hora** (232k contra 305k, com o loot das hunts testadas, abaixo do 2× das tabelas). As hunts testadas concordam: 1.659 e 2.057 kills por hora com diamond arrows contra 1.385 com burst arrows, e um pouco menos de lucro em preço de NPC (uns 270k contra 295k por hora, com as burst arrows de graça).
- **Sem imbuements nos números** (como nas hunts testadas): o mana leech de um imbuement Void baixa os supplies.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 2,7 vezes mais devagar que um paladin testado (quatro hunts de Heroes, 42 minutos, mais ou menos levels 201 a 227, distance 90, magic level 23; o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia), então kills, XP, loot e supplies por hora são 2,7 vezes os do modelo, até onde o respawn deixa. É um ritmo médio: uma hunt de 6 minutos com foco total foi 3,1 vezes o modelo (2,28M de Raw XP por hora). O modelo também gastou mais potions por kill que as hunts com a cura acima: 250 gold contra 139 com burst arrows, uns 172 contra 80 com diamond arrows. Então as potions caem para 56% abaixo do level 150 e para 46% a partir do 150.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um paladin típico: distance fighting na curva de skill dos guias públicos (97 no 200, 107 no 600, 115 no 1000), magic level 30 no 200, depois mais ou menos um level a cada 50 (35 no 400, 45 no 1000), o equipamento de paladin das estimativas públicas, a vida da Roda do Destino, um rift bow com burst arrows (diamond arrows a partir do 150) e nenhum imbuement (como nas hunts testadas). O paladin testado tinha distance 90 e magic level 23 por volta do 201, abaixo dessa curva. O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); os Barrages, novos demais para o Canary, usam o base power do TibiaWiki do mesmo jeito, o que bateu com o medidor de dano do paladin testado (Ethereal Barrage uns 44% do dano, flechas 37%, Divine Barrage 17%). Sem augments de magia da Roda. Magias de área acertam a puxada toda; as burst arrows acertam mais ou menos metade dos outros monstros em volta, as diamond arrows quase todos.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é a pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90, com cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), como parte da sua vida (meio box, como nas hunts testadas: melee inteiro de no máximo 5 monstros). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O paladin típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level mais ou menos 201 a 206, distance 90, magic level 23, 9,9 minutos, dezembro de 2026: 240 kills (Hero 100, Vicious Squire 76, Renegade Knight 37, Vile Grandmaster 25, Lich 2) = 1.452 por hora, **1,65M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki), 356k de supplies (os do Hunt Analyser, com as burst arrows) e 536k de cura por hora; o loot valeu uns 420k por hora em preço de NPC. A cura então: `exura san` com 90%, `exura gran san` com 70%. Meio box, sem imbuements, burst arrows, Sharpshooter ligada. Medidor de dano: Ethereal Barrage 46%, flechas 36%, Divine Barrage 18%, Divine Grenade nunca.
- **Hero Fortress de novo**, o mesmo paladin logo depois, level mais ou menos 206 a 211, 10,8 minutos, com a escada de cura acima: 249 kills (Hero 102, Vicious Squire 77, Renegade Knight 44, Vile Grandmaster 24, Lich 2) = 1.385 por hora, **1,57M de Raw XP por hora**, 229k de supplies (uns 36k deles em burst arrows) e 539k de cura por hora: a mesma cura com 37% menos potions por kill. O loot valeu uns 490k por hora em preço de NPC. O modelo antes da calibração, no 208: 547 kills por hora e 250 gold de potions por kill (a hunt: 139). Ela define o corte nas potions com burst arrows.
- **Hero Fortress com diamond arrows**, o mesmo paladin mais tarde, level mais ou menos 211 a 218, 15,1 minutos, o mesmo macro e a mesma cura: 418 kills (Hero 174, Vicious Squire 145, Renegade Knight 59, Vile Grandmaster 36, Lich 4) = 1.659 por hora, **1,86M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 353k de supplies (uns 234k deles em diamond arrows) e 421k de cura por hora: 34% menos cura por kill que com burst arrows. O loot valeu uns 650k por hora em preço de NPC. O modelo antes da calibração, no 214: 649 kills por hora e 174 gold de potions por kill (a hunt: 72).
- **Hero Fortress com foco total**, o mesmo paladin depois de outra hunt de 15 minutos (os números dela se perderam), level mais ou menos 225 a 227, 6,3 minutos, o mesmo setup: 216 kills (Hero 84, Vicious Squire 81, Renegade Knight 31, Vile Grandmaster 18, Lich 2) = 2.057 por hora, **2,28M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 432k de supplies (uns 234k deles em diamond arrows) e 501k de cura por hora; o loot valeu uns 636k por hora em preço de NPC. O modelo antes da calibração, no 225: 655 kills por hora e 170 gold de potions por kill (a hunt: 96). As quatro hunts, cada uma pesando pelo seu tempo, definem o fator 2,7 (esta sozinha: 3,1); as duas hunts com diamond definem o corte nas potions com diamond arrows. O loot das quatro hunts foi 1,2, 1,4, 1,6 e 1,3 vez o valor nas taxas de drop do Global (as hunts do sorcerer: 1,6 e 2,0, a do knight: 2,0): itens raros de crown balançam uma amostra curta, então o guia mantém o 2× do King Aslan.
- Para comparar, na mesma instância um knight level 235 fez 1.526 kills e 1,70M de Raw XP por hora (234k de supplies), e um sorcerer level 214 a 225 uns 1.700 kills e 1,9M de Raw XP por hora (81k de supplies): os outros guias.

## Levels 50–100

Melhor XP segura: Cyclop Edron (198k). Melhor lucro seguro: Cyclop Edron (46k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (38%) | 198k | 60k | 14k | 46k | 2,2 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (65%) | 397k | 285k | 23k | 262k | 3,5 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (67%) | 390k | 200k | 32k | 168k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (56%) | 239k | 0 | 49k | -49k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (514%) | 717k | 443k | 752k | -309k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -284k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (115%) | 325k | 172k | 161k | 11k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; mais lucro com puxadas de até 2: 39k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Stonerefiner (611k). Melhor lucro seguro: Stonerefiner (360k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (30%) | 611k | 439k | 83k | 355k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (38%) | 607k | 311k | 109k | 202k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (29%) | 354k | 0 | 52k | -52k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (26%) | 298k | 91k | 67k | 24k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (57%) | 1,10M | 580k | 225k | 355k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (273%) | 2,30M | 1,42M | 489k | 933k | 4,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (155%) | 274k | 145k | 688k | -543k | 1,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; recebe só 28% do dano físico e holy: as kills demoram mais |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,76M). Melhor lucro seguro: Hero Fortress (557k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (40%) | 1,76M | 926k | 369k | 557k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (30%) | 1,74M | 0 | 442k | -442k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -273k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (40%) | 1,01M | 436k | 334k | 102k | 3,1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (30%) | 772k | 396k | 293k | 102k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (20%) | 758k | 545k | 285k | 260k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (16%) | 365k | 111k | 274k | -162k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (102%) | 2,04M | 1,53M | 493k | 1,03M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (140%) | 1,19M | 642k | 521k | 121k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (192%) | 296k | 89k | 885k | -796k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe só 15% do dano físico e holy: as kills demoram mais |

## Levels 200–250

Melhor XP segura: Ravenous Lava Lurker (2,24M). Melhor lucro seguro: Hero Fortress (680k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (23%) | 2,24M | 0 | 466k | -466k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -273k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (31%) | 1,99M | 1,05M | 368k | 680k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (34%) | 1,32M | 643k | 342k | 301k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (23%) | 857k | 439k | 297k | 141k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 826k | 593k | 289k | 304k | 3,3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (77%) | 2,33M | 1,74M | 490k | 1,25M | 3,1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (77%) | 776k | 410k | 765k | -355k | 1,8 | Gazer Spectre 100%; recebe só 28% do dano físico e holy: as kills demoram mais; mais lucro um grupo por vez: -313k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (106%) | 1,41M | 760k | 521k | 239k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (145%) | 485k | 146k | 879k | -733k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe só 15% do dano físico e holy: as kills demoram mais |

## Levels 250–300

Melhor XP segura: Iksupan (2,07M). Melhor lucro seguro: Iksupan (1,24M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (33%) | 2,07M | 1,61M | 370k | 1,24M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (25%) | 2,02M | 1,07M | 363k | 704k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (18%) | 1,91M | 0 | 427k | -427k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -273k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 1,88M | 794k | 399k | 395k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (27%) | 1,39M | 677k | 339k | 338k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (12%) | 883k | 634k | 292k | 343k | 3,3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (80%) | 2,95M | 1,47M | 600k | 867k | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (62%) | 2,43M | 1,82M | 484k | 1,34M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (73%) | 2,34M | 1,40M | 559k | 844k | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (53%) | 2,31M | 1,50M | 527k | 978k | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (65%) | 1,82M | 1,16M | 431k | 732k | 1,7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (65%) | 1,31M | 440k | 460k | -19k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (74%) | 961k | 461k | 458k | 3k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (188%) | 5,54M | 2,21M | 895k | 1,32M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (102%) | 3,97M | 2,42M | 571k | 1,85M | 3,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (95%) | 3,91M | 1,94M | 645k | 1,29M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (121%) | 2,31M | 1,17M | 751k | 418k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (106%) | 1,11M | 523k | 683k | -159k | 2,8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (110%) | 963k | 432k | 458k | -26k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 300–350

Melhor XP segura: Asura Mirror (3,35M). Melhor lucro seguro: Iksupan (1,31M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 3,35M | 1,42M | 491k | 926k | 2,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (15%) | 2,42M | 0 | 461k | -461k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -273k/h |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (28%) | 2,14M | 1,67M | 364k | 1,31M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (21%) | 2,09M | 1,10M | 361k | 742k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (40%) | 2,08M | 1,35M | 509k | 840k | 2,0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (23%) | 1,40M | 683k | 337k | 346k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (80%) | 4,18M | 2,07M | 642k | 1,43M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (66%) | 3,15M | 1,57M | 596k | 970k | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (52%) | 2,51M | 1,88M | 480k | 1,40M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (61%) | 2,49M | 1,49M | 558k | 935k | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (72%) | 2,36M | 1,13M | 674k | 455k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (54%) | 1,95M | 1,24M | 429k | 814k | 1,7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (71%) | 1,63M | 881k | 520k | 361k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (55%) | 1,42M | 479k | 461k | 18k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (157%) | 5,88M | 2,35M | 844k | 1,50M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (85%) | 4,20M | 2,55M | 567k | 1,99M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (101%) | 2,45M | 1,24M | 745k | 495k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (89%) | 1,21M | 573k | 679k | -106k | 2,8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (92%) | 1,04M | 468k | 458k | 10k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

Melhor XP segura: Asura Mirror (3,68M). Melhor lucro seguro: Iksupan (1,44M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (35%) | 3,68M | 1,56M | 497k | 1,06M | 2,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (13%) | 2,71M | 0 | 465k | -465k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -273k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (38%) | 2,66M | 1,73M | 529k | 1,20M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (24%) | 2,33M | 1,81M | 370k | 1,44M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (18%) | 2,25M | 1,19M | 364k | 823k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (19%) | 1,47M | 718k | 340k | 378k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (73%) | 4,53M | 2,76M | 571k | 2,19M | 3,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (68%) | 4,46M | 2,21M | 644k | 1,56M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (57%) | 3,42M | 1,70M | 602k | 1,10M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (44%) | 2,75M | 2,06M | 485k | 1,57M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (53%) | 2,72M | 1,63M | 565k | 1,06M | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (62%) | 2,56M | 1,23M | 679k | 549k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (47%) | 2,04M | 1,31M | 430k | 876k | 1,7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (61%) | 1,78M | 961k | 525k | 436k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (47%) | 1,55M | 522k | 464k | 58k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (76%) | 1,33M | 627k | 681k | -54k | 2,8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (135%) | 6,30M | 2,52M | 833k | 1,68M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (87%) | 2,67M | 1,35M | 753k | 595k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (89%) | 2,53M | 1,13M | 659k | 475k | 2,6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 400–450

Melhor XP segura: Asura Mirror (4,15M). Melhor lucro seguro: Were Lions (1,61M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 4,15M | 1,75M | 494k | 1,26M | 3,5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 1,30M | 784k | 426k | 358k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (68%) | 4,92M | 3,00M | 571k | 2,42M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (74%) | 4,79M | 2,97M | 543k | 2,42M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (60%) | 4,69M | 2,32M | 642k | 1,68M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (70%) | 4,43M | 2,11M | 660k | 1,45M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (67%) | 4,32M | 2,17M | 627k | 1,54M | 4,3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (55%) | 3,80M | 1,89M | 614k | 1,27M | 3,2 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (56%) | 3,29M | 1,99M | 634k | 1,36M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (79%) | 2,98M | 1,83M | 681k | 1,15M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (66%) | 2,93M | 1,64M | 683k | 953k | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (54%) | 2,47M | 1,68M | 643k | 1,04M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (64%) | 1,57M | 906k | 500k | 406k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (57%) | 1,30M | 782k | 475k | 307k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (57%) | 1,04M | 681k | 472k | 209k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (87%) | 4,42M | 2,62M | 690k | 1,93M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (99%) | 3,22M | 1,84M | 959k | 878k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Asura Mirror (4,36M). Melhor lucro seguro: Were Lions (1,70M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 4,36M | 1,84M | 466k | 1,38M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (36%) | 3,22M | 2,09M | 535k | 1,56M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 1,38M | 836k | 427k | 408k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (60%) | 6,01M | 2,98M | 671k | 2,30M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (60%) | 5,12M | 3,12M | 568k | 2,55M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (66%) | 4,79M | 2,97M | 535k | 2,43M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (61%) | 4,77M | 2,39M | 621k | 1,77M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (77%) | 4,62M | 2,74M | 689k | 2,05M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (63%) | 4,61M | 2,20M | 656k | 1,54M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (50%) | 3,43M | 2,07M | 631k | 1,44M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (71%) | 3,09M | 1,90M | 677k | 1,22M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (59%) | 3,04M | 1,70M | 679k | 1,02M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (48%) | 2,59M | 1,76M | 642k | 1,12M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (57%) | 1,66M | 957k | 501k | 456k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (51%) | 1,36M | 818k | 472k | 346k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (51%) | 1,10M | 721k | 473k | 248k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (91%) | 3,44M | 1,97M | 979k | 988k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Asura Mirror (4,57M). Melhor lucro seguro: Were Lions (1,86M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (34%) | 4,57M | 1,93M | 462k | 1,47M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 3,84M | 1,91M | 592k | 1,32M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 2,42M | 1,46M | 574k | 888k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 1,37M | 938k | 458k | 481k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (54%) | 6,26M | 3,10M | 663k | 2,44M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (54%) | 5,29M | 3,22M | 564k | 2,65M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (55%) | 4,94M | 2,48M | 617k | 1,86M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (59%) | 4,85M | 3,00M | 529k | 2,47M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (57%) | 4,81M | 2,29M | 653k | 1,64M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (70%) | 4,78M | 2,84M | 683k | 2,15M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (53%) | 4,11M | 2,49M | 635k | 1,85M | 4,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (59%) | 3,62M | 2,02M | 710k | 1,31M | 2,8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (62%) | 3,40M | 1,96M | 721k | 1,24M | 2,2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (64%) | 3,25M | 2,00M | 677k | 1,32M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (56%) | 2,49M | 1,50M | 623k | 880k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (46%) | 1,16M | 757k | 472k | 285k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (82%) | 3,63M | 2,07M | 956k | 1,12M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Asura Mirror (4,66M). Melhor lucro seguro: Were Lions (1,95M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (31%) | 4,66M | 1,97M | 459k | 1,51M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 4,22M | 2,10M | 603k | 1,49M | 3,2 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (39%) | 3,50M | 2,12M | 619k | 1,50M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 2,80M | 1,91M | 637k | 1,27M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (34%) | 2,52M | 1,52M | 574k | 946k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (49%) | 6,44M | 3,19M | 661k | 2,53M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (49%) | 5,49M | 3,34M | 561k | 2,78M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | 5,35M | 2,68M | 619k | 2,06M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (51%) | 5,01M | 2,39M | 651k | 1,74M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (63%) | 4,96M | 2,94M | 680k | 2,26M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (54%) | 4,93M | 3,05M | 524k | 2,53M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (75%) | 3,79M | 2,17M | 947k | 1,22M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (53%) | 3,75M | 2,09M | 706k | 1,39M | 2,8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (57%) | 3,54M | 2,04M | 720k | 1,32M | 2,2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (58%) | 3,38M | 2,08M | 675k | 1,41M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (51%) | 2,60M | 1,57M | 622k | 943k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (42%) | 1,21M | 794k | 473k | 321k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (5,45M). Melhor lucro seguro: Prison -3 (2,40M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 5,45M | 2,70M | 631k | 2,07M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 4,82M | 2,93M | 537k | 2,40M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (29%) | 4,79M | 2,02M | 454k | 1,57M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,17M | 2,09M | 571k | 1,52M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (38%) | 3,86M | 2,34M | 627k | 1,71M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 2,92M | 1,99M | 637k | 1,36M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,74M | 1,65M | 576k | 1,08M | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 1,58M | 952k | 473k | 478k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 1,26M | 827k | 471k | 356k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (79%) | 7,42M | 2,97M | 782k | 2,18M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (51%) | 5,60M | 2,67M | 657k | 2,01M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (58%) | 5,12M | 3,04M | 677k | 2,36M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (49%) | 5,03M | 3,11M | 520k | 2,59M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (68%) | 3,93M | 2,25M | 942k | 1,31M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | 3,88M | 2,17M | 705k | 1,46M | 2,8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (52%) | 3,68M | 2,12M | 719k | 1,40M | 2,2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (53%) | 3,48M | 2,14M | 671k | 1,47M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Prison -3 (5,57M). Melhor lucro seguro: Prison -3 (2,84M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 5,57M | 3,39M | 553k | 2,84M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (37%) | 5,54M | 2,74M | 624k | 2,12M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (27%) | 4,89M | 2,07M | 451k | 1,61M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 4,81M | 2,29M | 626k | 1,66M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 4,75M | 2,39M | 590k | 1,80M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 3,97M | 2,40M | 624k | 1,78M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 3,66M | 2,50M | 678k | 1,82M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 2,90M | 1,75M | 572k | 1,18M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 2,02M | 1,16M | 502k | 662k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 1,72M | 958k | 463k | 496k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 1,66M | 999k | 474k | 525k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (35%) | 1,33M | 871k | 474k | 397k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | 7,59M | 3,03M | 772k | 2,26M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (54%) | 5,30M | 3,15M | 674k | 2,47M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (46%) | 5,28M | 3,27M | 512k | 2,76M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (63%) | 4,11M | 2,35M | 941k | 1,41M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (49%) | 3,62M | 2,23M | 670k | 1,56M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Winter Court (7,02M). Melhor lucro seguro: Prison -3 (3,07M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 7,02M | 3,48M | 648k | 2,83M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 5,94M | 3,62M | 551k | 3,07M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (39%) | 5,62M | 2,82M | 606k | 2,21M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,45M | 2,60M | 641k | 1,96M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (25%) | 4,96M | 2,10M | 449k | 1,65M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (38%) | 4,89M | 1,65M | 704k | 943k | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (38%) | 4,69M | 2,84M | 627k | 2,21M | 4,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (37%) | 3,79M | 2,58M | 676k | 1,91M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 3,61M | 2,02M | 669k | 1,35M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 3,11M | 1,88M | 582k | 1,29M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 2,91M | 1,75M | 622k | 1,13M | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (37%) | 2,11M | 1,22M | 503k | 713k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (33%) | 1,37M | 900k | 473k | 427k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (68%) | 7,80M | 3,12M | 768k | 2,35M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (50%) | 5,43M | 3,22M | 669k | 2,55M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (59%) | 4,23M | 2,42M | 939k | 1,48M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (53%) | 3,95M | 2,43M | 659k | 1,77M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (7,15M). Melhor lucro seguro: Prison -3 (3,17M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 7,15M | 3,54M | 641k | 2,90M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (36%) | 6,10M | 3,71M | 548k | 3,17M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 5,95M | 2,99M | 603k | 2,38M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 5,64M | 2,69M | 639k | 2,05M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 5,34M | 3,30M | 501k | 2,80M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (23%) | 5,09M | 2,15M | 448k | 1,70M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (40%) | 5,04M | 3,04M | 629k | 2,42M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 4,27M | 2,38M | 698k | 1,68M | 2,8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 3,86M | 2,64M | 672k | 1,96M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 3,20M | 1,93M | 581k | 1,35M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 3,19M | 1,92M | 627k | 1,30M | 2,2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 3,08M | 2,02M | 713k | 1,31M | 2,2 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 2,32M | 1,43M | 515k | 911k | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 2,17M | 1,25M | 501k | 751k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (63%) | 8,02M | 3,20M | 765k | 2,44M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (57%) | 6,11M | 3,63M | 695k | 2,93M | 3,7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (55%) | 4,39M | 2,51M | 936k | 1,57M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (7,32M). Melhor lucro seguro: Prison -3 (3,28M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 7,32M | 3,62M | 638k | 2,99M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 6,36M | 3,03M | 639k | 2,39M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 6,29M | 3,83M | 545k | 3,28M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (59%) | 8,20M | 3,28M | 756k | 2,52M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (54%) | 6,28M | 3,73M | 691k | 3,04M | 3,7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (65%) | 4,14M | 668k | 969k | -301k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (103%) | 6,69M | 4,09M | 1,25M | 2,84M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (128%) | 6,23M | 3,96M | 2,08M | 1,87M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (142%) | 5,87M | 3,97M | 2,07M | 1,89M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (148%) | 5,26M | 4,18M | 2,72M | 1,46M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (141%) | 5,02M | 2,67M | 2,36M | 319k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (101%) | 4,85M | 2,82M | 1,37M | 1,45M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (101%) | 4,30M | 2,18M | 1,82M | 357k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (119%) | 3,10M | 1,71M | 2,27M | -561k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -346k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (111%) | 2,22M | 1,40M | 1,07M | 329k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (7,55M). Melhor lucro seguro: Prison -3 (3,35M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (32%) | 7,55M | 3,74M | 634k | 3,10M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (36%) | 6,54M | 3,12M | 637k | 2,48M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (32%) | 6,40M | 3,89M | 541k | 3,35M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (56%) | 8,44M | 3,37M | 752k | 2,62M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (51%) | 6,43M | 3,81M | 686k | 3,13M | 3,7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (62%) | 4,30M | 694k | 972k | -278k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (97%) | 6,89M | 4,21M | 1,22M | 2,99M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (120%) | 6,41M | 4,07M | 2,05M | 2,02M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (135%) | 6,26M | 3,33M | 2,90M | 437k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (134%) | 6,08M | 4,11M | 2,05M | 2,06M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (140%) | 5,45M | 4,33M | 2,70M | 1,63M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (95%) | 5,00M | 2,91M | 1,35M | 1,56M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (95%) | 4,45M | 2,26M | 1,80M | 459k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (112%) | 3,20M | 1,76M | 2,23M | -472k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -301k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (104%) | 2,32M | 1,46M | 1,06M | 401k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,97M). Melhor lucro seguro: Prison -3 (3,56M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 7,97M | 3,95M | 644k | 3,30M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (34%) | 6,87M | 3,28M | 644k | 2,63M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (31%) | 6,76M | 4,12M | 557k | 3,56M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (32%) | 6,64M | 3,33M | 605k | 2,73M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (53%) | 8,77M | 3,50M | 758k | 2,75M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (58%) | 4,44M | 716k | 975k | -258k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (92%) | 7,19M | 4,39M | 1,22M | 3,17M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (114%) | 6,69M | 4,24M | 2,06M | 2,18M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (128%) | 6,54M | 3,48M | 2,91M | 572k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (127%) | 6,32M | 4,27M | 2,05M | 2,22M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (132%) | 5,66M | 4,50M | 2,70M | 1,80M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (90%) | 5,22M | 3,04M | 1,35M | 1,69M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (90%) | 4,62M | 2,34M | 1,79M | 556k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (105%) | 3,33M | 1,83M | 2,23M | -395k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -260k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (98%) | 2,41M | 1,52M | 1,05M | 474k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (8,15M). Melhor lucro seguro: Prison -3 (3,66M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (29%) | 8,15M | 4,03M | 641k | 3,39M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (33%) | 7,06M | 3,37M | 643k | 2,72M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | 6,91M | 4,21M | 547k | 3,66M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (30%) | 6,83M | 3,43M | 604k | 2,82M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (50%) | 8,92M | 3,56M | 753k | 2,81M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (55%) | 4,57M | 737k | 975k | -238k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (87%) | 7,38M | 4,51M | 1,21M | 3,30M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (108%) | 6,88M | 4,37M | 2,05M | 2,31M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (121%) | 6,71M | 3,58M | 2,89M | 689k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (120%) | 6,52M | 4,41M | 2,04M | 2,37M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (125%) | 5,85M | 4,66M | 2,70M | 1,96M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (85%) | 5,38M | 3,14M | 1,35M | 1,79M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (85%) | 4,79M | 2,43M | 1,79M | 643k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (100%) | 3,45M | 1,90M | 2,23M | -332k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -228k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (93%) | 2,51M | 1,58M | 1,04M | 538k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Winter Court (8,24M). Melhor lucro seguro: Prison -3 (3,79M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (27%) | 8,24M | 4,08M | 634k | 3,45M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (31%) | 7,22M | 3,44M | 640k | 2,80M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (27%) | 7,13M | 4,34M | 545k | 3,79M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (29%) | 6,94M | 3,48M | 601k | 2,88M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (48%) | 9,08M | 3,63M | 745k | 2,88M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (52%) | 4,68M | 756k | 972k | -217k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (82%) | 7,60M | 4,64M | 1,19M | 3,46M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (102%) | 7,08M | 4,49M | 2,03M | 2,46M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (115%) | 6,93M | 3,69M | 2,86M | 831k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (114%) | 6,71M | 4,54M | 2,01M | 2,52M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (119%) | 6,01M | 4,78M | 2,66M | 2,12M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (81%) | 5,52M | 3,22M | 1,32M | 1,90M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (81%) | 4,93M | 2,50M | 1,76M | 743k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (95%) | 3,55M | 1,96M | 2,20M | -246k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -183k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (89%) | 2,59M | 1,63M | 1,02M | 611k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 100: antes disso o paladin típico não consegue matar os monstros: eles recebem 28% do dano físico e holy.
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias e a lista de magias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, flechas, magias e as mudanças de vocação do 15.25 (Barrages, stances).
- TibiaQA (citando a notícia do 15.25): a área dos Barrages.
- Canary (servidor open-source): spawns, ataques e resistências dos monstros, fórmulas de dano das magias, o requisito da Roda do Divine Grenade.
- tibiamaps.io para os links.
