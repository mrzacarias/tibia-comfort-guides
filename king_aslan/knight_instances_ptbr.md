# Hunts instanciadas do King Aslan: knight (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um knight solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos de knight](../README.md), calibrado com uma hunt testada (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o knight típico aguenta com segurança: 50: 385k (Stonerefiner); 100: 1,25M (Hero Fortress); 150: 1,48M (Hero Fortress); 200: 1,65M (Hero Fortress); 250: 2,82M (Asura Mirror); 300: 3,18M (Asura Mirror); 400: 3,80M (Winter Court); 500: 5,44M (Winter Court); 600: 5,67M (Winter Court); 800: 6,58M (Nagas); 1000: 7,21M (Nagas).
- **Perigo:** algumas instâncias batem mais forte do que o knight típico da faixa aguenta. Elas continuam nas tabelas, marcadas como **Difícil** ou **Mortal**: um set melhor, imbuements de proteção, mais levels ou um time resolvem.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: `exori gran` > `exori scu` > `exori min`. Abaixo do level 90 (sem `exori gran` ainda) o `exori` entra no lugar.
  - Um monstro: `exori ico scu` > `exori gran ico`.
  - Cura: `exura ico` com 90% de vida, `exura gran ico` com 70%, great health potion com 50%, great mana potion com 60% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **O Blood Rage (`utito tempo`) não entra nos números.** Na hunt de Heroes testada ele deu uns **15% a mais de kills e Raw XP** e **uns 25% a mais de lucro** (as lutas acabam antes, então menos magias e mana potions por kill), mas **uns 50% a mais de cura**: você leva 15% a mais de dano. Ligue enquanto a cura estiver confortável; troque para o Protector (`utamo tempo`) quando um box der errado.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com uma hunt real:** o knight típico do modelo matou 2,3 vezes mais devagar que um knight level 235 testado (o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia), então kills, XP, loot e supplies por hora são 2,3 vezes os do modelo, até onde o respawn deixa. Os supplies por kill já batiam.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é o knight típico dos guias públicos: o equipamento e a curva de skill deles abaixo do level 500, e a partir do 500 um knight 500+ comprado, com espada elemental escolhida para os monstros. Kit: Basic Vampirism e dois Basic Voids (capacete e arma). Roda do Destino: augment I do Front Sweep a partir do 100, Combat Mastery a partir do 300.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90: cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura ico`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida. **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O knight típico não tem nenhuma das defesas de fim de jogo (perks de defesa da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite: um knight level 235 caçou a instância de Heroes, sugerida a partir do level 50. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level 235, sword 91, 10 minutos, dezembro de 2026: 256 kills (Hero 98, Vicious Squire 95, Renegade Knight 37, Vile Grandmaster 24, Lich 2) = 1.526 por hora, **1,70M de Raw XP por hora** (a Raw XP do Hunt Analyser é exatamente os kills vezes a experiência do TibiaWiki), 234k de supplies e 288k de cura por hora; o loot valeu 124k em preço de NPC nesses 10 minutos (uns 740k por hora; o Hunt Analyser disse 800k com os preços dele). O modelo antes da calibração, no 235: 668 kills, 728k de Raw XP, 110k de supplies por hora. Esta hunt define o fator 2,3; a faixa de level da instância (0–150) não impediu um knight 235.
- **Hero Fortress com Blood Rage** (`utito tempo`), o mesmo knight logo depois, 10 minutos: 305 kills = 1.760 por hora, **1,96M de Raw XP por hora**, 208k de supplies e 433k de cura por hora; o loot valeu 147k em preço de NPC (uns 845k por hora, lucro de uns 640k contra 510k sem a stance). Raw XP por ponto de cura: 4,5, contra 6,0 sem ela.

## Levels 50–100

Melhor XP segura: Stonerefiner (385k). Melhor lucro seguro: Stonerefiner (201k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (36%) | 385k | 276k | 75k | 201k | 3,3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (27%) | 379k | 0 | 125k | -125k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (39%) | 374k | 191k | 141k | 50k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | 206k | 63k | 52k | 11k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (68%) | 501k | 264k | 330k | -66k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; mais lucro um grupo por vez: -39k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (380%) | 898k | 556k | 1,17M | -610k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -552k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Hero Fortress (1,25M). Melhor lucro seguro: Hero Fortress (336k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (38%) | 1,25M | 660k | 324k | 336k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (19%) | 1,25M | 0 | 478k | -478k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -69k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 553k | 397k | 102k | 296k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (28%) | 553k | 283k | 147k | 136k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (9%) | 269k | 82k | 71k | 11k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (183%) | 2,00M | 1,24M | 1,12M | 119k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

Sem números aqui: Gazer Spectre.

## Levels 150–200

Melhor XP segura: Hero Fortress (1,48M). Melhor lucro seguro: Hero Fortress (496k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (23%) | 1,48M | 781k | 285k | 496k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (26%) | 994k | 484k | 237k | 247k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (17%) | 644k | 330k | 117k | 213k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | 630k | 452k | 87k | 366k | 3,3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 574k | 0 | 159k | -159k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -34k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (5%) | 305k | 93k | 63k | 30k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 1,63M | 1,22M | 682k | 542k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (87%) | 935k | 505k | 1,05M | -543k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -300k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Hero Fortress (1,65M). Melhor lucro seguro: Hero Fortress (606k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (16%) | 1,65M | 871k | 265k | 606k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (18%) | 1,12M | 546k | 229k | 317k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (6%) | 753k | 541k | 74k | 467k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (12%) | 728k | 373k | 115k | 258k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (8%) | 488k | 0 | 89k | -89k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -19k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (3%) | 351k | 107k | 59k | 48k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (44%) | 1,83M | 1,37M | 629k | 740k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (64%) | 1,08M | 585k | 1,02M | -431k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -227k/h |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Asura Mirror (2,82M). Melhor lucro seguro: Iksupan (934k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (34%) | 2,82M | 1,19M | 604k | 589k | 3,5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (37%) | 1,93M | 1,25M | 782k | 473k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (35%) | 1,90M | 1,42M | 588k | 832k | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (38%) | 1,69M | 1,01M | 800k | 214k | 2,2 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | 1,69M | 890k | 247k | 643k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (37%) | 1,62M | 1,03M | 386k | 648k | 1,7 | Fury 100% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (16%) | 1,58M | 1,23M | 295k | 934k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (37%) | 1,28M | 431k | 583k | -152k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (14%) | 1,15M | 562k | 213k | 350k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (58%) | 3,13M | 1,55M | 1,29M | 255k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (79%) | 3,10M | 1,92M | 1,06M | 861k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | 3,04M | 1,85M | 1,35M | 500k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 593k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (47%) | 2,49M | 1,24M | 1,00M | 233k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (52%) | 1,81M | 868k | 1,28M | -415k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: -132k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (77%) | 1,80M | 805k | 1,44M | -632k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -302k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (75%) | 1,52M | 771k | 2,06M | -1,29M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -602k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (51%) | 1,16M | 623k | 996k | -372k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -188k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (54%) | 254k | 130k | 1,30M | -1,17M | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; recebe 43% do dano físico: uma arma elemental ajuda |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (122%) | 4,20M | 1,68M | 2,58M | -898k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -662k/h |

## Levels 300–350

Melhor XP segura: Asura Mirror (3,18M). Melhor lucro seguro: Iksupan (1,01M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 3,18M | 1,35M | 569k | 777k | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 2,71M | 1,35M | 941k | 405k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (30%) | 2,10M | 1,36M | 719k | 646k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (29%) | 1,99M | 1,49M | 521k | 969k | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (36%) | 1,93M | 1,16M | 815k | 344k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 1,77M | 935k | 223k | 712k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (31%) | 1,75M | 1,12M | 339k | 776k | 1,7 | Fury 100% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (13%) | 1,64M | 1,28M | 268k | 1,01M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (31%) | 1,42M | 478k | 545k | -67k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (12%) | 1,20M | 586k | 179k | 407k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (36%) | 1,06M | 509k | 547k | -38k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (48%) | 3,43M | 1,70M | 1,24M | 464k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (67%) | 3,42M | 2,08M | 1,45M | 629k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 817k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (65%) | 3,32M | 2,05M | 979k | 1,07M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (64%) | 1,97M | 884k | 1,38M | -496k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -220k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (62%) | 1,67M | 846k | 2,00M | -1,15M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -531k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (42%) | 1,28M | 690k | 956k | -266k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -121k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (53%) | 87k | 43k | 660k | -616k | 2,8 | Gazer Spectre 42%, Ripper Spectre 26%, Arachnophobica 20%; recebe 33% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -273k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (101%) | 4,50M | 1,80M | 2,46M | -664k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -497k/h |

## Levels 350–400

Melhor XP segura: Winter Court (3,64M). Melhor lucro seguro: Were Lions (1,19M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 3,64M | 1,80M | 1,21M | 598k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (31%) | 3,40M | 1,44M | 553k | 883k | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (38%) | 3,15M | 1,56M | 1,03M | 539k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 2,63M | 885k | 1,09M | -207k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: -10k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (39%) | 2,33M | 1,74M | 549k | 1,19M | 3,5 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (26%) | 2,29M | 1,49M | 708k | 783k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (37%) | 2,15M | 1,03M | 1,20M | -171k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: 24k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (30%) | 2,08M | 1,24M | 798k | 446k | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (26%) | 1,93M | 1,24M | 344k | 891k | 1,7 | Fury 100% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | 1,93M | 1,01M | 222k | 793k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (11%) | 1,81M | 1,41M | 270k | 1,14M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Seguro (36%) | 1,38M | 746k | 946k | -200k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -76k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (10%) | 1,31M | 640k | 183k | 458k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (57%) | 3,70M | 2,25M | 1,45M | 797k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 981k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | 3,50M | 2,16M | 958k | 1,21M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (55%) | 2,13M | 955k | 1,38M | -421k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -170k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (53%) | 1,81M | 917k | 2,02M | -1,10M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -488k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (47%) | 127k | 63k | 1,53M | -1,47M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 34% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -1,24M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (86%) | 4,86M | 1,94M | 2,45M | -515k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -382k/h |

## Levels 400–450

Melhor XP segura: Winter Court (3,80M). Melhor lucro seguro: Were Lions (1,27M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 3,80M | 1,88M | 1,18M | 706k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (27%) | 3,53M | 1,49M | 520k | 971k | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 3,04M | 1,45M | 1,14M | 305k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (36%) | 2,89M | 1,45M | 968k | 480k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (33%) | 2,65M | 1,60M | 1,10M | 496k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 2,35M | 1,42M | 872k | 550k | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 2,34M | 1,30M | 1,25M | 56k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro um grupo por vez: 134k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 2,32M | 1,58M | 1,38M | 199k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 244k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 1,54M | 887k | 725k | 162k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 1,26M | 760k | 589k | 171k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 1,01M | 658k | 666k | -7k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (75%) | 5,01M | 2,00M | 2,40M | -394k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -292k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (50%) | 3,81M | 2,32M | 1,40M | 918k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,09M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (54%) | 3,63M | 2,16M | 1,39M | 768k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (49%) | 3,62M | 2,24M | 916k | 1,32M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (65%) | 2,46M | 1,41M | 2,44M | -1,03M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -444k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (49%) | 2,37M | 1,46M | 1,41M | 45k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: 110k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Winter Court (4,78M). Melhor lucro seguro: Were Lions (1,34M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 4,78M | 2,36M | 1,40M | 967k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 3,79M | 2,31M | 1,19M | 1,12M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,20M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 3,69M | 1,85M | 1,20M | 657k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (24%) | 3,58M | 1,51M | 480k | 1,03M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 3,50M | 1,67M | 1,25M | 418k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 3,39M | 1,14M | 1,32M | -181k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 85k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (36%) | 3,16M | 1,91M | 1,25M | 660k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 2,72M | 1,52M | 1,45M | 69k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro um grupo por vez: 189k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 2,45M | 1,48M | 845k | 635k | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 2,40M | 1,64M | 1,34M | 296k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro com puxadas de até 2: 320k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 2,18M | 1,31M | 1,12M | 196k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 230k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (40%) | 1,99M | 1,30M | 1,42M | -121k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 43k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 1,62M | 994k | 818k | 176k | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 1,61M | 926k | 702k | 224k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (67%) | 5,16M | 2,06M | 2,34M | -280k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -208k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (47%) | 3,77M | 2,24M | 1,35M | 885k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (57%) | 2,57M | 1,47M | 2,40M | -934k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -390k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (5,44M). Melhor lucro seguro: Were Hyenas (1,82M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | 5,44M | 2,69M | 1,07M | 1,63M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (32%) | 4,41M | 2,21M | 973k | 1,24M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (35%) | 4,40M | 2,68M | 1,06M | 1,62M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,73M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (33%) | 4,28M | 2,04M | 1,07M | 971k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (39%) | 4,24M | 2,51M | 1,13M | 1,39M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 4,09M | 1,38M | 1,15M | 233k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 335k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (36%) | 3,98M | 2,46M | 646k | 1,82M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 3,91M | 2,25M | 1,50M | 752k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 3,74M | 2,26M | 1,04M | 1,22M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (33%) | 3,35M | 1,87M | 1,31M | 564k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 3,06M | 1,88M | 1,19M | 694k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (31%) | 2,96M | 2,02M | 1,12M | 899k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (27%) | 2,88M | 1,74M | 662k | 1,08M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 2,87M | 1,88M | 1,61M | 267k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 358k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 2,69M | 1,62M | 988k | 631k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (37%) | 2,61M | 1,49M | 1,57M | -74k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (54%) | 5,78M | 2,31M | 1,93M | 379k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (5,56M). Melhor lucro seguro: Were Hyenas (1,92M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 5,56M | 2,75M | 1,03M | 1,72M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (29%) | 4,52M | 2,27M | 942k | 1,33M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (31%) | 4,49M | 2,73M | 1,02M | 1,71M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,81M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (30%) | 4,39M | 2,09M | 1,04M | 1,05M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 4,38M | 2,60M | 1,10M | 1,50M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 4,22M | 2,43M | 1,55M | 879k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (30%) | 4,14M | 1,40M | 1,10M | 297k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 380k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (33%) | 4,10M | 2,54M | 613k | 1,92M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (32%) | 3,84M | 2,32M | 1,01M | 1,32M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 3,55M | 1,98M | 1,34M | 637k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (38%) | 3,20M | 1,83M | 1,90M | -70k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 111k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (36%) | 3,12M | 1,92M | 1,15M | 772k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (28%) | 3,04M | 2,08M | 1,09M | 984k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (24%) | 2,97M | 1,79M | 639k | 1,16M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 2,93M | 1,92M | 1,57M | 350k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 2: 421k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 2,76M | 1,67M | 960k | 706k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (49%) | 5,97M | 2,38M | 1,91M | 477k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (5,67M). Melhor lucro seguro: Were Hyenas (2,00M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (25%) | 5,67M | 2,81M | 990k | 1,82M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (26%) | 4,64M | 2,33M | 913k | 1,42M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | 4,62M | 2,81M | 992k | 1,82M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,92M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (28%) | 4,48M | 2,13M | 1,00M | 1,13M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (32%) | 4,46M | 2,64M | 1,06M | 1,58M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 4,32M | 2,49M | 1,52M | 971k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (28%) | 4,32M | 1,46M | 1,08M | 373k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 425k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (30%) | 4,16M | 2,58M | 575k | 2,00M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (29%) | 3,93M | 2,37M | 974k | 1,40M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (35%) | 3,65M | 2,04M | 1,32M | 720k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (40%) | 3,37M | 1,93M | 1,94M | -16k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 168k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (33%) | 3,22M | 1,98M | 1,13M | 856k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 3,14M | 2,06M | 1,64M | 414k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 2: 488k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (26%) | 3,12M | 2,13M | 1,06M | 1,07M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (22%) | 3,03M | 1,83M | 610k | 1,22M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (31%) | 2,85M | 1,72M | 937k | 781k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | 6,04M | 2,41M | 1,85M | 561k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (5,79M). Melhor lucro seguro: Were Hyenas (2,05M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | 5,79M | 2,87M | 948k | 1,92M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 5,48M | 3,25M | 1,34M | 1,91M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (24%) | 4,72M | 2,37M | 872k | 1,50M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (26%) | 4,71M | 2,87M | 950k | 1,92M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,01M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (25%) | 4,60M | 2,19M | 974k | 1,22M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (32%) | 4,46M | 2,57M | 1,49M | 1,08M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (26%) | 4,38M | 1,48M | 1,04M | 440k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 2: 476k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (17%) | 4,17M | 2,07M | 616k | 1,46M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (27%) | 4,03M | 2,43M | 942k | 1,49M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (32%) | 3,73M | 2,08M | 1,28M | 804k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (37%) | 3,48M | 1,99M | 1,91M | 80k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 229k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (30%) | 3,27M | 2,01M | 1,08M | 931k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (35%) | 3,22M | 2,11M | 1,61M | 504k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 2: 571k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (24%) | 3,18M | 2,17M | 1,02M | 1,15M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (20%) | 3,12M | 1,89M | 585k | 1,30M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (28%) | 2,94M | 1,77M | 902k | 867k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (41%) | 6,16M | 2,46M | 1,81M | 655k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Nagas (6,25M). Melhor lucro seguro: Prison -3 (2,11M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (38%) | 6,25M | 2,50M | 1,76M | 738k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (21%) | 5,87M | 2,91M | 908k | 2,00M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | 5,76M | 3,41M | 1,33M | 2,09M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (24%) | 4,83M | 2,94M | 922k | 2,02M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,11M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (22%) | 4,81M | 2,41M | 838k | 1,58M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (24%) | 4,70M | 2,24M | 943k | 1,30M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (30%) | 4,56M | 2,62M | 1,46M | 1,17M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (24%) | 4,48M | 1,51M | 1,00M | 508k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (12%) | 4,24M | 1,79M | 268k | 1,52M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (25%) | 4,12M | 2,49M | 912k | 1,58M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (29%) | 3,80M | 2,12M | 1,24M | 878k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (34%) | 3,57M | 2,04M | 1,87M | 167k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 285k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (29%) | 3,37M | 2,07M | 1,06M | 1,02M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (22%) | 3,28M | 2,24M | 998k | 1,24M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (33%) | 3,28M | 2,15M | 1,57M | 584k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 2: 634k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (19%) | 3,21M | 1,94M | 561k | 1,38M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (26%) | 3,01M | 1,82M | 883k | 933k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Nagas (6,33M). Melhor lucro seguro: True Asura (2,21M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (36%) | 6,33M | 2,53M | 1,71M | 821k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (20%) | 5,99M | 2,97M | 870k | 2,10M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 5,91M | 3,51M | 1,30M | 2,21M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (21%) | 4,95M | 2,49M | 811k | 1,68M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (23%) | 4,87M | 2,96M | 874k | 2,09M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,17M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (22%) | 4,82M | 2,30M | 915k | 1,38M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (28%) | 4,68M | 2,70M | 1,43M | 1,27M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (22%) | 4,58M | 1,54M | 967k | 578k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro com puxadas de até 2: 606k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (11%) | 4,31M | 1,82M | 257k | 1,56M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (23%) | 4,22M | 2,55M | 881k | 1,67M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (27%) | 3,91M | 2,18M | 1,21M | 966k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (32%) | 3,66M | 2,09M | 1,83M | 259k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 343k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (26%) | 3,44M | 2,11M | 1,02M | 1,09M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (30%) | 3,36M | 2,20M | 1,53M | 669k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 2: 711k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (20%) | 3,33M | 2,27M | 959k | 1,32M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (18%) | 3,29M | 1,99M | 536k | 1,45M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (24%) | 3,08M | 1,86M | 851k | 1,01M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Nagas (6,58M). Melhor lucro seguro: True Asura (2,31M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (33%) | 6,58M | 2,63M | 1,70M | 930k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (19%) | 6,09M | 3,02M | 828k | 2,19M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (33%) | 6,02M | 3,57M | 1,25M | 2,31M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (19%) | 5,03M | 2,53M | 772k | 1,75M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (23%) | 5,00M | 3,04M | 933k | 2,11M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,26M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (39%) | 3,51M | 567k | 2,25M | -1,68M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -819k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (78%) | 5,76M | 3,65M | 4,73M | -1,08M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -449k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (61%) | 5,38M | 3,29M | 2,86M | 433k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (75%) | 4,20M | 2,65M | 4,87M | -2,22M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -1,00M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (58%) | 4,14M | 2,41M | 3,00M | -585k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -307k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (58%) | 3,88M | 1,97M | 3,78M | -1,81M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -825k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (66%) | 2,75M | 1,51M | 4,65M | -3,14M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,71M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (88%) | 5,27M | 3,56M | 5,06M | -1,50M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -608k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (104%) | 4,87M | 3,87M | 6,48M | -2,60M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -1,14M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (88%) | 4,86M | 2,59M | 6,37M | -3,78M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,71M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Nagas (6,63M). Melhor lucro seguro: True Asura (2,41M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (31%) | 6,63M | 2,65M | 1,64M | 1,00M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (17%) | 6,17M | 3,05M | 788k | 2,27M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (31%) | 6,13M | 3,63M | 1,22M | 2,41M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (18%) | 5,11M | 2,57M | 739k | 1,83M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (20%) | 5,09M | 3,10M | 811k | 2,29M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,35M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (36%) | 3,60M | 581k | 2,23M | -1,65M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -798k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (73%) | 5,87M | 3,73M | 4,69M | -960k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -373k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (57%) | 5,51M | 3,37M | 2,83M | 540k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (59%) | 5,18M | 3,02M | 3,84M | -820k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -241k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (71%) | 4,32M | 2,72M | 4,85M | -2,13M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -943k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (55%) | 3,97M | 2,02M | 3,75M | -1,73M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -768k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (62%) | 2,83M | 1,56M | 4,64M | -3,09M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,66M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (83%) | 5,39M | 3,64M | 5,02M | -1,38M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -536k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (97%) | 4,98M | 3,96M | 6,44M | -2,47M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -1,07M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (83%) | 4,96M | 2,64M | 6,31M | -3,67M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,65M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Nagas (6,98M). Melhor lucro seguro: True Asura (2,61M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (29%) | 6,98M | 2,79M | 1,64M | 1,15M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (16%) | 6,62M | 3,28M | 818k | 2,46M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (29%) | 6,48M | 3,84M | 1,23M | 2,61M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (17%) | 5,41M | 2,72M | 752k | 1,97M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (19%) | 5,41M | 3,30M | 833k | 2,46M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,52M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (34%) | 3,73M | 602k | 2,21M | -1,61M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -763k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (69%) | 6,12M | 3,88M | 4,69M | -801k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -277k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (54%) | 5,72M | 3,50M | 2,82M | 675k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (78%) | 5,60M | 3,78M | 5,02M | -1,24M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -451k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (56%) | 5,39M | 3,14M | 3,86M | -716k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -172k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (67%) | 4,46M | 2,81M | 4,86M | -2,05M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -888k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (51%) | 4,09M | 2,07M | 3,73M | -1,66M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -719k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (58%) | 2,90M | 1,60M | 4,62M | -3,02M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,63M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (82%) | 5,48M | 2,92M | 6,90M | -3,97M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,59M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (92%) | 5,17M | 4,12M | 6,43M | -2,31M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -969k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Nagas (7,08M). Melhor lucro seguro: True Asura (2,73M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (28%) | 7,08M | 2,83M | 1,60M | 1,23M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (15%) | 6,73M | 3,33M | 778k | 2,55M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (27%) | 6,61M | 3,92M | 1,19M | 2,73M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (16%) | 5,50M | 2,76M | 716k | 2,04M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (18%) | 5,46M | 3,32M | 789k | 2,53M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,62M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (32%) | 3,82M | 616k | 2,18M | -1,56M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -728k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (65%) | 6,26M | 3,97M | 4,65M | -675k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -196k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (51%) | 5,86M | 3,58M | 2,79M | 792k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (74%) | 5,74M | 3,88M | 4,99M | -1,11M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -371k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Difícil (78%) | 5,61M | 2,99M | 6,84M | -3,85M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,54M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (53%) | 5,52M | 3,22M | 3,82M | -608k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -103k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (59%) | 4,74M | 2,41M | 4,48M | -2,08M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -666k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (63%) | 4,57M | 2,88M | 4,82M | -1,93M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -823k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (55%) | 2,98M | 1,64M | 4,59M | -2,95M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,57M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (87%) | 5,31M | 4,23M | 6,40M | -2,18M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -888k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Nagas (7,21M). Melhor lucro seguro: True Asura (2,85M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (26%) | 7,21M | 2,88M | 1,56M | 1,32M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (15%) | 6,78M | 3,36M | 731k | 2,62M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (26%) | 6,77M | 4,02M | 1,16M | 2,85M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (15%) | 5,61M | 2,81M | 683k | 2,13M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (17%) | 5,56M | 3,38M | 754k | 2,63M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,69M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (31%) | 3,91M | 630k | 2,15M | -1,52M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -690k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (62%) | 6,40M | 4,06M | 4,61M | -544k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -113k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (48%) | 6,00M | 3,67M | 2,76M | 912k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (70%) | 5,87M | 3,97M | 4,94M | -974k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -290k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Difícil (74%) | 5,77M | 3,08M | 6,81M | -3,74M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,47M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (50%) | 5,65M | 3,30M | 3,79M | -495k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -30k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (56%) | 4,85M | 2,46M | 4,43M | -1,97M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -613k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (60%) | 4,70M | 2,97M | 4,79M | -1,83M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -757k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (52%) | 3,05M | 1,68M | 4,55M | -2,87M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,51M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (83%) | 5,45M | 4,33M | 6,36M | -2,03M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -814k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 200: antes disso o knight típico não consegue matar os monstros: eles recebem 15% do dano físico.
- **Burster Spectre** (a partir do level 150): sem números abaixo do level 500, quando o knight típico ganha uma espada elemental: antes disso o knight típico não consegue matar os monstros: eles recebem 0% do dano físico.
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, magias (valores de junho de 2026).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros.
- tibiamaps.io para os links.
