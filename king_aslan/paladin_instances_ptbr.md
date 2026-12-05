# Hunts instanciadas do King Aslan: paladin (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um paladin solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para paladin e calibrado com quatro hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o paladin típico aguenta com segurança: 50: 216k (Cyclop Edron); 100: 1,30M (Ravenous Lava Lurker); 150: 1,76M (Hero Fortress); 200: 2,24M (Ravenous Lava Lurker); 250: 3,69M (Asura Mirror); 300: 3,78M (Asura Mirror); 400: 4,61M (Winter Court); 500: 6,26M (Winter Court); 600: 6,65M (Winter Court); 800: 7,32M (Winter Court); 1000: 9,08M (Nagas).
- **Perigo:** um paladin tem mais ou menos dois terços da vida de um knight. Instâncias que batem forte demais ficam **Difíceis** (a sua vida cai de 40% a 80% na pior rodada, com a cura contada) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O paladin testado caçou a instância de Heroes mais ou menos nos levels 201 a 227, onde ela aparece como Segura (uns 13%).
- **Posicionamento:** os números contam no máximo 4 monstros colados em você (um meio box encostado numa parede tem 5, um box de canto 3). Kitar (andar com a puxada atrás de você) leva menos dano que qualquer box: use onde uma instância aparece como Difícil.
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
- **Calibrado com hunts reais:** o modelo matou 2,7 vezes mais devagar que um paladin testado (quatro hunts de Heroes, 42 minutos, mais ou menos levels 201 a 227, distance 90, magic level 23; o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia), então kills, XP, loot e supplies por hora são 2,7 vezes os do modelo, até onde o respawn deixa. É um ritmo médio: uma hunt de 6 minutos com foco total foi 3,1 vezes o modelo (2,28M de Raw XP por hora). O modelo também gastou mais potions por kill que as hunts com a cura acima: 242 gold contra 139 com burst arrows, uns 166 contra 80 com diamond arrows. Então as potions caem para 57% abaixo do level 150 e para 48% a partir do 150.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um paladin típico: distance fighting na curva de skill dos guias públicos (97 no 200, 107 no 600, 115 no 1000), magic level 30 no 200, depois mais ou menos um level a cada 50 (35 no 400, 45 no 1000), o equipamento de paladin das estimativas públicas, a vida da Roda do Destino, um rift bow com burst arrows (diamond arrows a partir do 150) e nenhum imbuement (como nas hunts testadas). O paladin testado tinha distance 90 e magic level 23 por volta do 201, abaixo dessa curva. O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); os Barrages, novos demais para o Canary, usam o base power do TibiaWiki do mesmo jeito, o que bateu com o medidor de dano do paladin testado (Ethereal Barrage uns 44% do dano, flechas 37%, Divine Barrage 17%). Sem augments de magia da Roda. Magias de área acertam a puxada toda; as burst arrows acertam mais ou menos metade dos outros monstros em volta, as diamond arrows quase todos.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90: cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura gran san`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida (no máximo 4 monstros colados em você: um meio box encostado numa parede tem 5, um box de canto 3). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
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
- **Hero Fortress de novo**, o mesmo paladin logo depois, level mais ou menos 206 a 211, 10,8 minutos, com a escada de cura acima: 249 kills (Hero 102, Vicious Squire 77, Renegade Knight 44, Vile Grandmaster 24, Lich 2) = 1.385 por hora, **1,57M de Raw XP por hora**, 229k de supplies (uns 36k deles em burst arrows) e 539k de cura por hora: a mesma cura com 37% menos potions por kill. O loot valeu uns 490k por hora em preço de NPC. O modelo antes da calibração, no 208: 547 kills por hora e 242 gold de potions por kill (a hunt: 139). Ela define o corte nas potions com burst arrows.
- **Hero Fortress com diamond arrows**, o mesmo paladin mais tarde, level mais ou menos 211 a 218, 15,1 minutos, o mesmo macro e a mesma cura: 418 kills (Hero 174, Vicious Squire 145, Renegade Knight 59, Vile Grandmaster 36, Lich 4) = 1.659 por hora, **1,86M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 353k de supplies (uns 234k deles em diamond arrows) e 421k de cura por hora: 34% menos cura por kill que com burst arrows. O loot valeu uns 650k por hora em preço de NPC. O modelo antes da calibração, no 214: 649 kills por hora e 168 gold de potions por kill (a hunt: 72).
- **Hero Fortress com foco total**, o mesmo paladin depois de outra hunt de 15 minutos (os números dela se perderam), level mais ou menos 225 a 227, 6,3 minutos, o mesmo setup: 216 kills (Hero 84, Vicious Squire 81, Renegade Knight 31, Vile Grandmaster 18, Lich 2) = 2.057 por hora, **2,28M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 432k de supplies (uns 234k deles em diamond arrows) e 501k de cura por hora; o loot valeu uns 636k por hora em preço de NPC. O modelo antes da calibração, no 225: 655 kills por hora e 164 gold de potions por kill (a hunt: 96). As quatro hunts, cada uma pesando pelo seu tempo, definem o fator 2,7 (esta sozinha: 3,1); as duas hunts com diamond definem o corte nas potions com diamond arrows. O loot das quatro hunts foi 1,2, 1,4, 1,6 e 1,3 vez o valor nas taxas de drop do Global (as hunts do sorcerer: 1,6 e 2,0, a do knight: 2,0): itens raros de crown balançam uma amostra curta, então o guia mantém o 2× do King Aslan.
- Para comparar, na mesma instância um knight level 235 fez 1.526 kills e 1,70M de Raw XP por hora (234k de supplies), e um sorcerer level 214 a 225 uns 1.700 kills e 1,9M de Raw XP por hora (81k de supplies): os outros guias.

## Levels 50–100

Melhor XP segura: Cyclop Edron (216k). Melhor lucro seguro: Cyclop Edron (50k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (35%) | 216k | 66k | 16k | 50k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (52%) | 398k | 204k | 30k | 174k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (45%) | 397k | 285k | 22k | 263k | 3,5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (41%) | 239k | 0 | 50k | -50k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (481%) | 717k | 443k | 720k | -277k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -256k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (96%) | 325k | 172k | 150k | 22k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; mais lucro um grupo por vez: 48k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,30M). Melhor lucro seguro: Hero Fortress (454k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (23%) | 1,30M | 0 | 324k | -324k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -53k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (29%) | 1,26M | 667k | 213k | 454k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (20%) | 635k | 325k | 94k | 231k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (14%) | 611k | 439k | 84k | 355k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (12%) | 298k | 91k | 68k | 23k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (225%) | 2,30M | 1,42M | 482k | 940k | 4,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (116%) | 274k | 145k | 700k | -556k | 1,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; recebe só 28% do dano físico e holy: as kills demoram mais |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,76M). Melhor lucro seguro: Hero Fortress (556k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (18%) | 1,76M | 926k | 371k | 556k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (15%) | 1,74M | 0 | 451k | -451k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -274k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (22%) | 1,18M | 575k | 352k | 223k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (14%) | 772k | 396k | 295k | 101k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | 758k | 545k | 287k | 258k | 3,3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (71%) | 2,04M | 1,53M | 502k | 1,02M | 3,1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (71%) | 584k | 309k | 793k | -484k | 1,8 | Gazer Spectre 100%; recebe só 28% do dano físico e holy: as kills demoram mais; mais lucro um grupo por vez: -441k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (109%) | 1,19M | 642k | 532k | 110k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (161%) | 296k | 89k | 914k | -824k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe só 15% do dano físico e holy: as kills demoram mais |

## Levels 200–250

Melhor XP segura: Ravenous Lava Lurker (2,24M). Melhor lucro seguro: Hero Fortress (679k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 2,24M | 0 | 477k | -477k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -275k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (14%) | 1,99M | 1,05M | 370k | 679k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | 1,32M | 643k | 346k | 297k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (11%) | 857k | 439k | 299k | 140k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (7%) | 826k | 593k | 291k | 302k | 3,3 | Stonerefiner 100% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (49%) | 2,33M | 1,74M | 500k | 1,24M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (78%) | 1,41M | 760k | 532k | 228k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (49%) | 776k | 410k | 788k | -378k | 1,8 | Gazer Spectre 100%; recebe só 28% do dano físico e holy: as kills demoram mais; mais lucro um grupo por vez: -328k/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (118%) | 485k | 146k | 907k | -761k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe só 15% do dano físico e holy: as kills demoram mais |

## Levels 250–300

Melhor XP segura: Asura Mirror (3,69M). Melhor lucro seguro: Were Lions (1,33M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 3,69M | 1,56M | 475k | 1,08M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (37%) | 2,48M | 1,61M | 549k | 1,06M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (38%) | 2,43M | 1,82M | 493k | 1,33M | 3,1 | Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (17%) | 2,07M | 1,61M | 376k | 1,24M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 2,02M | 1,07M | 364k | 703k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (9%) | 1,91M | 0 | 436k | -436k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -275k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (39%) | 1,62M | 973k | 478k | 495k | 1,8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (13%) | 1,39M | 677k | 343k | 334k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | 3,97M | 2,42M | 570k | 1,85M | 3,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (68%) | 3,91M | 1,94M | 644k | 1,29M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (56%) | 2,95M | 1,47M | 612k | 855k | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (41%) | 1,82M | 1,16M | 439k | 723k | 1,7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (61%) | 1,52M | 818k | 531k | 287k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (42%) | 1,31M | 440k | 470k | -29k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (50%) | 961k | 461k | 468k | -7k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (165%) | 5,54M | 2,21M | 924k | 1,29M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (97%) | 2,31M | 1,17M | 770k | 399k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (94%) | 1,94M | 872k | 640k | 231k | 2,2 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (82%) | 1,11M | 523k | 699k | -176k | 2,8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; recebe só 41% do dano físico e holy: as kills demoram mais |

## Levels 300–350

Melhor XP segura: Asura Mirror (3,78M). Melhor lucro seguro: Were Lions (1,39M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (33%) | 3,78M | 1,60M | 469k | 1,13M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 2,72M | 1,35M | 583k | 768k | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (30%) | 2,68M | 1,74M | 544k | 1,20M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (31%) | 2,51M | 1,88M | 489k | 1,39M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (8%) | 2,42M | 0 | 471k | -471k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -275k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (34%) | 2,33M | 1,40M | 556k | 841k | 2,2 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (14%) | 2,14M | 1,67M | 369k | 1,30M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | 2,09M | 1,10M | 362k | 740k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (34%) | 1,95M | 1,24M | 438k | 806k | 1,7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 1,42M | 479k | 471k | 8k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (75%) | 4,20M | 2,60M | 545k | 2,05M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (62%) | 4,20M | 2,55M | 566k | 1,99M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (56%) | 4,18M | 2,07M | 642k | 1,43M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (80%) | 2,45M | 1,24M | 764k | 476k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (79%) | 2,32M | 1,04M | 659k | 379k | 2,6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (50%) | 1,63M | 881k | 531k | 350k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (68%) | 1,21M | 573k | 695k | -122k | 2,8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (41%) | 1,05M | 503k | 467k | 35k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (137%) | 5,88M | 2,35M | 871k | 1,48M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

## Levels 350–400

Melhor XP segura: Asura Mirror (4,17M). Melhor lucro seguro: Were Lions (1,63M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (28%) | 4,17M | 1,76M | 475k | 1,29M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 3,42M | 1,70M | 615k | 1,08M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (25%) | 2,93M | 1,91M | 548k | 1,36M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (37%) | 2,82M | 2,11M | 485k | 1,63M | 3,4 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (34%) | 2,72M | 1,63M | 579k | 1,05M | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (7%) | 2,71M | 0 | 475k | -475k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -274k/h |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (12%) | 2,33M | 1,81M | 376k | 1,44M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (8%) | 2,25M | 1,19M | 366k | 822k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (28%) | 2,04M | 1,31M | 438k | 867k | 1,7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (29%) | 1,55M | 522k | 474k | 48k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (35%) | 1,15M | 550k | 468k | 82k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (55%) | 5,60M | 2,77M | 674k | 2,10M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (63%) | 4,61M | 2,85M | 554k | 2,30M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (52%) | 4,53M | 2,76M | 571k | 2,19M | 3,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (68%) | 2,67M | 1,35M | 772k | 575k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (67%) | 2,53M | 1,13M | 667k | 468k | 2,6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (43%) | 1,78M | 961k | 536k | 426k | 2,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (58%) | 1,33M | 627k | 698k | -71k | 2,8 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 20%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (117%) | 6,30M | 2,52M | 859k | 1,66M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

## Levels 400–450

Melhor XP segura: Winter Court (4,61M). Melhor lucro seguro: Prison -3 (1,99M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 4,61M | 2,28M | 641k | 1,64M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (24%) | 4,32M | 1,82M | 471k | 1,35M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 4,17M | 2,54M | 547k | 1,99M | 3,3 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 3,89M | 1,93M | 619k | 1,31M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (40%) | 3,29M | 1,99M | 645k | 1,34M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 2,47M | 1,68M | 661k | 1,02M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (30%) | 2,19M | 1,32M | 588k | 734k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 1,30M | 782k | 485k | 297k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (55%) | 4,79M | 2,97M | 545k | 2,42M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (49%) | 4,58M | 2,30M | 628k | 1,67M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (52%) | 4,43M | 2,11M | 671k | 1,44M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (70%) | 4,42M | 2,62M | 701k | 1,92M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (63%) | 2,98M | 1,83M | 694k | 1,14M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | 2,93M | 1,64M | 703k | 933k | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (48%) | 1,57M | 906k | 510k | 395k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (41%) | 1,04M | 681k | 481k | 199k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (83%) | 3,28M | 1,88M | 968k | 908k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Winter Court (4,92M). Melhor lucro seguro: Prison -3 (2,43M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 4,92M | 2,44M | 640k | 1,80M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 4,92M | 3,00M | 566k | 2,43M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (21%) | 4,36M | 1,84M | 468k | 1,38M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 4,12M | 1,97M | 650k | 1,32M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (33%) | 4,01M | 1,99M | 612k | 1,38M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (36%) | 3,74M | 1,88M | 587k | 1,29M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 3,43M | 2,07M | 643k | 1,43M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (33%) | 2,59M | 1,76M | 660k | 1,10M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,44M | 1,48M | 586k | 890k | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 1,42M | 791k | 471k | 319k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 1,36M | 818k | 483k | 336k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (36%) | 1,10M | 721k | 482k | 239k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (48%) | 4,79M | 2,97M | 536k | 2,43M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (62%) | 4,62M | 2,74M | 700k | 2,04M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (73%) | 3,44M | 1,97M | 947k | 1,02M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (55%) | 3,09M | 1,90M | 689k | 1,21M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (42%) | 1,66M | 957k | 511k | 446k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (6,26M). Melhor lucro seguro: Prison -3 (2,66M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (37%) | 6,26M | 3,10M | 656k | 2,44M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 5,29M | 3,22M | 562k | 2,66M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,94M | 2,48M | 620k | 1,86M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (18%) | 4,57M | 1,93M | 463k | 1,47M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (39%) | 4,37M | 2,71M | 531k | 2,18M | 4,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 4,30M | 2,05M | 647k | 1,40M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 4,29M | 1,45M | 735k | 711k | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (38%) | 4,11M | 2,49M | 629k | 1,86M | 4,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (37%) | 3,27M | 2,23M | 703k | 1,53M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 3,19M | 1,78M | 698k | 1,08M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,65M | 1,60M | 593k | 1,01M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (37%) | 1,76M | 1,01M | 511k | 502k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (32%) | 1,44M | 869k | 484k | 386k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (32%) | 1,16M | 757k | 481k | 276k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (55%) | 4,78M | 2,84M | 694k | 2,14M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (65%) | 3,63M | 2,07M | 945k | 1,13M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (49%) | 3,25M | 2,00M | 690k | 1,31M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (6,44M). Melhor lucro seguro: Prison -3 (2,78M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 6,44M | 3,19M | 654k | 2,53M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 5,49M | 3,34M | 559k | 2,78M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,42M | 2,58M | 668k | 1,92M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (37%) | 5,35M | 2,68M | 620k | 2,06M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (39%) | 4,93M | 3,05M | 526k | 2,53M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (16%) | 4,66M | 1,97M | 461k | 1,51M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (37%) | 4,43M | 2,68M | 631k | 2,05M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 3,75M | 2,09M | 725k | 1,37M | 2,8 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (33%) | 3,41M | 2,32M | 700k | 1,63M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 2,75M | 1,66M | 592k | 1,07M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 2,74M | 1,65M | 645k | 1,01M | 2,2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (40%) | 2,69M | 1,76M | 738k | 1,02M | 2,2 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 1,85M | 1,06M | 512k | 553k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | 7,27M | 2,90M | 815k | 2,09M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (50%) | 4,96M | 2,94M | 690k | 2,25M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (59%) | 3,79M | 2,17M | 944k | 1,22M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (51%) | 3,58M | 2,20M | 671k | 1,53M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (6,65M). Melhor lucro seguro: Prison -3 (2,89M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 6,65M | 3,29M | 649k | 2,64M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (31%) | 5,66M | 3,44M | 556k | 2,89M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,66M | 2,70M | 659k | 2,04M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | 5,46M | 2,74M | 614k | 2,12M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (35%) | 5,03M | 3,11M | 522k | 2,59M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (14%) | 4,79M | 2,02M | 456k | 1,57M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (34%) | 4,60M | 2,78M | 629k | 2,15M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 4,22M | 2,35M | 752k | 1,60M | 3,1 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 3,68M | 2,51M | 686k | 1,82M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 3,68M | 2,12M | 738k | 1,38M | 2,2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 3,48M | 2,14M | 683k | 1,46M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 3,33M | 2,18M | 801k | 1,38M | 2,9 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (39%) | 2,91M | 1,75M | 648k | 1,11M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (32%) | 2,88M | 1,74M | 594k | 1,15M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (67%) | 7,42M | 2,97M | 805k | 2,16M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (45%) | 5,12M | 3,04M | 687k | 2,35M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (54%) | 3,93M | 2,25M | 939k | 1,31M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (6,84M). Melhor lucro seguro: Prison -3 (2,98M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 6,84M | 3,39M | 644k | 2,74M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (34%) | 5,85M | 2,79M | 655k | 2,13M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (28%) | 5,80M | 3,53M | 551k | 2,98M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (30%) | 5,67M | 2,85M | 612k | 2,24M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (32%) | 5,28M | 3,27M | 514k | 2,76M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (13%) | 4,89M | 2,07M | 453k | 1,61M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (31%) | 4,77M | 2,88M | 628k | 2,26M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (36%) | 4,40M | 2,45M | 751k | 1,70M | 3,1 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (35%) | 3,84M | 2,62M | 685k | 1,94M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (36%) | 3,83M | 2,21M | 737k | 1,47M | 2,2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (37%) | 3,62M | 2,23M | 682k | 1,55M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (36%) | 3,45M | 2,26M | 798k | 1,46M | 2,9 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (39%) | 3,12M | 1,88M | 645k | 1,23M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (29%) | 3,00M | 1,81M | 594k | 1,22M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (61%) | 7,59M | 3,03M | 795k | 2,24M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (52%) | 5,80M | 3,44M | 711k | 2,73M | 3,7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (49%) | 4,11M | 2,35M | 938k | 1,41M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Winter Court (7,02M). Melhor lucro seguro: Prison -3 (3,07M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (26%) | 7,02M | 3,48M | 640k | 2,84M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (32%) | 5,99M | 2,85M | 652k | 2,20M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (26%) | 5,94M | 3,62M | 549k | 3,07M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (28%) | 5,81M | 2,92M | 610k | 2,31M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | 5,43M | 3,22M | 680k | 2,54M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (30%) | 5,34M | 3,30M | 508k | 2,79M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (32%) | 5,06M | 1,71M | 723k | 983k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (29%) | 4,89M | 2,96M | 625k | 2,33M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (33%) | 4,48M | 2,50M | 747k | 1,76M | 3,1 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (33%) | 3,97M | 2,29M | 738k | 1,55M | 2,2 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (39%) | 3,95M | 2,43M | 664k | 1,76M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (32%) | 3,92M | 2,67M | 682k | 1,99M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 3,78M | 2,48M | 821k | 1,66M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (40%) | 3,44M | 1,96M | 851k | 1,11M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (36%) | 3,21M | 1,93M | 644k | 1,29M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (27%) | 3,11M | 1,88M | 594k | 1,28M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (57%) | 7,80M | 3,12M | 791k | 2,32M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (7,15M). Melhor lucro seguro: Prison -3 (3,17M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (24%) | 7,15M | 3,54M | 634k | 2,91M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (29%) | 6,17M | 2,94M | 649k | 2,29M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (24%) | 6,10M | 3,71M | 546k | 3,17M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (26%) | 5,95M | 2,99M | 605k | 2,38M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (36%) | 5,60M | 3,32M | 679k | 2,64M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 5,40M | 3,11M | 824k | 2,29M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (27%) | 5,34M | 3,30M | 502k | 2,80M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (30%) | 5,13M | 1,73M | 716k | 1,01M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (26%) | 5,04M | 3,04M | 622k | 2,42M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 4,83M | 2,70M | 735k | 1,96M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (40%) | 4,30M | 2,46M | 933k | 1,53M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (30%) | 4,06M | 2,77M | 679k | 2,09M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (36%) | 4,02M | 2,47M | 657k | 1,81M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (35%) | 3,91M | 2,56M | 819k | 1,74M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (34%) | 3,33M | 2,01M | 644k | 1,36M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (25%) | 3,20M | 1,93M | 592k | 1,34M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (53%) | 8,02M | 3,20M | 788k | 2,42M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (7,32M). Melhor lucro seguro: Prison -3 (3,29M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (22%) | 7,32M | 3,62M | 631k | 2,99M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (27%) | 6,36M | 3,03M | 646k | 2,38M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (22%) | 6,29M | 3,83M | 543k | 3,29M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (24%) | 6,15M | 3,09M | 602k | 2,48M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (49%) | 8,20M | 3,28M | 779k | 2,50M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (55%) | 4,14M | 668k | 1,00M | -333k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (90%) | 6,69M | 4,09M | 1,23M | 2,86M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (113%) | 6,23M | 3,96M | 2,06M | 1,89M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (133%) | 6,07M | 3,24M | 3,05M | 190k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro com puxadas de até 2: 233k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (119%) | 5,60M | 3,79M | 1,99M | 1,80M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (138%) | 5,26M | 4,18M | 2,79M | 1,39M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (86%) | 4,85M | 2,82M | 1,35M | 1,47M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (90%) | 4,30M | 2,18M | 1,89M | 288k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (108%) | 3,10M | 1,71M | 2,33M | -629k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -374k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (100%) | 2,22M | 1,40M | 1,11M | 292k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (7,55M). Melhor lucro seguro: Prison -3 (3,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (20%) | 7,55M | 3,74M | 627k | 3,11M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (25%) | 6,54M | 3,12M | 644k | 2,47M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (39%) | 6,43M | 3,81M | 695k | 3,12M | 3,7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (21%) | 6,40M | 3,89M | 539k | 3,36M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (46%) | 8,44M | 3,37M | 774k | 2,60M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (51%) | 4,30M | 694k | 1,00M | -310k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (84%) | 6,89M | 4,21M | 1,21M | 3,00M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (106%) | 6,41M | 4,07M | 2,03M | 2,04M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (125%) | 6,26M | 3,33M | 3,00M | 333k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro com puxadas de até 2: 355k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (122%) | 6,08M | 4,11M | 2,09M | 2,02M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (129%) | 5,45M | 4,33M | 2,77M | 1,56M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (81%) | 5,00M | 2,91M | 1,33M | 1,59M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (85%) | 4,45M | 2,26M | 1,86M | 391k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (101%) | 3,20M | 1,76M | 2,30M | -538k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -329k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (94%) | 2,32M | 1,46M | 1,10M | 366k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,97M). Melhor lucro seguro: True Asura (3,95M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (19%) | 7,97M | 3,95M | 637k | 3,31M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | 7,88M | 4,67M | 725k | 3,95M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (24%) | 6,87M | 3,28M | 651k | 2,62M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (20%) | 6,76M | 4,12M | 554k | 3,56M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (43%) | 8,77M | 3,50M | 781k | 2,72M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (79%) | 7,19M | 4,39M | 1,21M | 3,19M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (76%) | 5,22M | 3,04M | 1,33M | 1,71M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (80%) | 4,62M | 2,34M | 1,86M | 488k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (48%) | 4,44M | 716k | 1,01M | -290k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (100%) | 6,69M | 4,24M | 2,04M | 2,20M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (118%) | 6,54M | 3,48M | 3,02M | 468k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (115%) | 6,32M | 4,27M | 2,09M | 2,19M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (122%) | 5,66M | 4,50M | 2,77M | 1,73M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (96%) | 3,33M | 1,83M | 2,29M | -461k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -288k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (89%) | 2,41M | 1,52M | 1,08M | 439k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (8,15M). Melhor lucro seguro: True Asura (4,08M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (18%) | 8,15M | 4,03M | 634k | 3,40M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (36%) | 8,09M | 4,80M | 724k | 4,08M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (22%) | 7,06M | 3,37M | 651k | 2,71M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (18%) | 6,91M | 4,21M | 545k | 3,66M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (41%) | 8,92M | 3,56M | 776k | 2,79M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (75%) | 7,38M | 4,51M | 1,19M | 3,32M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (72%) | 5,38M | 3,14M | 1,32M | 1,82M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (76%) | 4,79M | 2,43M | 1,85M | 575k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (46%) | 4,57M | 737k | 1,01M | -270k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (95%) | 6,88M | 4,37M | 2,03M | 2,34M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (112%) | 6,71M | 3,58M | 2,99M | 587k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (109%) | 6,52M | 4,41M | 2,08M | 2,33M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (115%) | 5,85M | 4,66M | 2,77M | 1,89M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (90%) | 3,45M | 1,90M | 2,29M | -397k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -255k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (84%) | 2,51M | 1,58M | 1,08M | 503k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Nagas (9,08M). Melhor lucro seguro: True Asura (4,18M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (38%) | 9,08M | 3,63M | 767k | 2,86M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (34%) | 8,26M | 4,90M | 718k | 4,18M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (17%) | 8,24M | 4,08M | 628k | 3,45M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (21%) | 7,22M | 3,44M | 647k | 2,79M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (17%) | 7,13M | 4,34M | 543k | 3,80M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (40%) | 2,50M | 403k | 678k | -275k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (71%) | 7,60M | 4,64M | 1,17M | 3,48M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (74%) | 5,77M | 3,37M | 1,34M | 2,02M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (72%) | 4,93M | 2,50M | 1,82M | 677k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (79%) | 2,59M | 1,63M | 1,05M | 577k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (105%) | 7,30M | 4,93M | 2,19M | 2,74M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (90%) | 7,08M | 4,49M | 2,01M | 2,49M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (106%) | 6,93M | 3,69M | 2,96M | 729k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (109%) | 6,01M | 4,78M | 2,73M | 2,05M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (86%) | 3,55M | 1,96M | 2,27M | -310k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -209k/h |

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
