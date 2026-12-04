# Hunts instanciadas do King Aslan: sorcerer (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um sorcerer solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para sorcerer e calibrado com uma hunt testada (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o sorcerer típico aguenta com segurança: 50: nenhuma segura; 100: nenhuma segura; 150: 317k (Cyclop Edron); 200: 599k (Ravenous Lava Lurker); 250: 650k (Ravenous Lava Lurker); 300: 712k (Ravenous Lava Lurker); 400: 1,08M (Ancient Scarab); 500: 2,50M (Hero Fortress); 600: 2,98M (Hero Fortress); 800: 3,12M (Hero Fortress); 1000: 3,39M (Hero Fortress).
- **Perigo:** um sorcerer tem mais ou menos um terço da vida de um knight, então a maioria das instâncias fica **Difícil** (a pior rodada tira de 40% a 80% da sua vida) ou **Mortal** até o level 300 ou mais. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O Perigo é cauteloso para sorcerer: o sorcerer testado caçou a instância de Heroes no level 118, onde ela aparece como Mortal. O Mana Buffer do 15.25 (um golpe que te mataria gasta mana no lugar, 10 de mana por ponto de dano) é um último socorro; os números não contam com ele.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: Death Echo (`exevo mort ora`, a partir do level 120) > Avalanche rune. Abaixo do 120, só Avalanche.
  - Oito ou mais: Hell's Core (`exevo gran mas flam`) primeiro. Os números só dão ele às puxadas de 8 monstros.
  - Um monstro: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. Um Hell's Core logo depois do Death Echo dá dano de death.
  - Cura: `exura` com 90% de vida, `exura gran` com 70%, `exura vita` com 40%, strong health potion com 50%, great mana potion com 70% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**. As Avalanche runes contam como supplies (64 gold cada).
- **Os tiros de staff e wand dão mana desde o 15.25** (uns 32k de mana por hora com uma dream blossom staff), então os supplies de um sorcerer ficam bem abaixo dos de um knight na mesma instância.
- **O Magic Shield (`utamo vita`) não está no macro nem nos números.**
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com uma hunt real:** o modelo matou 3,3 vezes mais devagar que um sorcerer level 118 com magic level 83 testado (o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia), então kills, XP, loot e supplies por hora são 3,3 vezes os do modelo, até onde o respawn deixa. As lutas do modelo também duram cerca do dobro por kill das reais, então ele gastou bem mais supplies por kill que a hunt (127 gold contra 50): os supplies ficam em 39%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um sorcerer típico: magic level 95 no 200, depois mais ou menos um level a cada 25 (100 no 300, 108 no 500, 120 no 1000), o equipamento de mago das estimativas públicas com spellbook, a vida da Roda do Destino, uma dream blossom staff a partir do 80 (energy, 18 de mana por tiro) e nenhum imbuement (como na hunt testada): o mana leech de um imbuement Void baixa os supplies. O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); o Death Echo, novo demais para o Canary, usa o base power do TibiaWiki do mesmo jeito. Sem augments de magia da Roda. Magias de área acertam a puxada toda.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é a pior rodada: a puxada do percentil 90 com o ataque mais forte de cada monstro caindo nos mesmos 2 segundos, como parte da sua vida (meio box encostado numa parede, como na hunt testada: melee inteiro de no máximo 5 monstros). **Seguro** é até 40% (o limite dos guias públicos), **Difícil** até 80%, **Mortal** acima disso. É um número cauteloso: rodadas reais raramente juntam todos os ataques.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O sorcerer típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite.

- A partir do level 0: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level 118, magic level 83, 9,6 minutos, dezembro de 2026 (10,8M de XP: uns 14 levels ganhos durante): 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1.643 por hora, **1,83M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki, com 54 pontos de diferença), 82k de supplies e 260k de cura por hora; o loot valeu 98k em preço de NPC (uns 610k por hora; o Hunt Analyser disse 819k com os preços dele). Isso é 1,6 vez o valor nas taxas de drop do Global: itens raros de crown balançam uma amostra de 10 minutos, então o guia mantém o 2× do King Aslan. O modelo antes da calibração, no 125 (meio da hunt) com magic level 83: 500 kills, 545k de Raw XP por hora, 127 gold de supplies por kill (a hunt: 50), dano recebido de 617k por hora depois do fator de ritmo (a cura da hunt: 260k). Esta hunt define o fator 3,3 e o corte nos supplies. Jogada em meio box encostado numa parede, sem imbuements, sem Magic Shield.
- Para comparar, um knight level 235 na mesma instância fez 1.526 kills e 1,70M de Raw XP por hora, com 234k de supplies (o guia de knight).

## Levels 50–100

Nenhuma instância é segura para o sorcerer típico no 50; a menos perigosa: Cyclop Edron (72% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Difícil (72%) | 241k | 73k | 17k | 57k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Mortal (2113%) | 1,49M | 922k | 448k | 473k | 4,0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Mortal (288%) | 927k | 489k | 158k | 331k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Mortal (99%) | 636k | 0 | 59k | -59k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Mortal (197%) | 574k | 294k | 56k | 239k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Mortal (330%) | 566k | 406k | 42k | 364k | 3,3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Mortal (524%) | 455k | 241k | 214k | 26k | 1,1 | Gazer Spectre 100% |

## Levels 100–150

Nenhuma instância é segura para o sorcerer típico no 100; a menos perigosa: Cyclop Edron (41% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Difícil (58%) | 300k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Difícil (41%) | 276k | 84k | 0 | 84k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Mortal (1243%) | 2,24M | 1,39M | 234k | 1,16M | 4,0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Mortal (167%) | 1,33M | 701k | 94k | 607k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Mortal (308%) | 1,07M | 564k | 133k | 431k | 1,1 | Gazer Spectre 100% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Mortal (191%) | 704k | 506k | 15k | 491k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Mortal (121%) | 696k | 356k | 27k | 329k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Melhor XP segura: Cyclop Edron (317k). Melhor lucro seguro: Cyclop Edron (97k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (29%) | 317k | 97k | 0 | 97k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Difícil (41%) | 461k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (652%) | 2,51M | 1,35M | 275k | 1,08M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (540%) | 1,99M | 1,49M | 194k | 1,30M | 2,9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (1010%) | 1,78M | 537k | 459k | 77k | 2,7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Mortal (189%) | 728k | 314k | 48k | 266k | 2,7 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 200–250

Melhor XP segura: Ravenous Lava Lurker (599k). Melhor lucro seguro: Cyclop Edron (133k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (31%) | 599k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (40%) | 461k | 140k | 7k | 133k | 2,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Difícil (75%) | 948k | 486k | 24k | 462k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (491%) | 2,86M | 1,54M | 247k | 1,30M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (418%) | 2,28M | 1,71M | 177k | 1,53M | 2,9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (782%) | 2,08M | 628k | 357k | 271k | 2,7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Mortal (155%) | 1,07M | 464k | 68k | 396k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 250–300

Melhor XP segura: Ravenous Lava Lurker (650k). Melhor lucro seguro: Cyclop Edron (149k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (26%) | 650k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (39%) | 499k | 152k | 7k | 145k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (74%) | 2,13M | 1,12M | 69k | 1,05M | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Difícil (61%) | 980k | 502k | 19k | 483k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (908%) | 5,73M | 2,29M | 733k | 1,56M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (443%) | 3,85M | 1,90M | 300k | 1,60M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (334%) | 3,15M | 1,56M | 212k | 1,35M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (402%) | 2,54M | 1,29M | 550k | 737k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (629%) | 2,19M | 1,33M | 135k | 1,20M | 2,8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (177%) | 2,04M | 861k | 108k | 753k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Mortal (81%) | 2,00M | 1,56M | 81k | 1,48M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (282%) | 1,96M | 1,28M | 180k | 1,10M | 2,0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (241%) | 1,95M | 656k | 127k | 529k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (452%) | 1,68M | 1,07M | 125k | 945k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (516%) | 1,57M | 704k | 169k | 535k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (242%) | 1,48M | 711k | 126k | 585k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (415%) | 1,30M | 597k | 125k | 472k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (346%) | 503k | 301k | 260k | 41k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 300–350

Melhor XP segura: Ravenous Lava Lurker (712k). Melhor lucro seguro: Cyclop Edron (150k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (22%) | 712k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (33%) | 500k | 152k | 6k | 147k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (71%) | 2,46M | 1,30M | 59k | 1,24M | 4,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (69%) | 2,02M | 1,58M | 80k | 1,50M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (68%) | 1,00M | 722k | 8k | 713k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Difícil (52%) | 985k | 504k | 18k | 486k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (767%) | 5,99M | 2,39M | 701k | 1,69M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (374%) | 4,00M | 1,98M | 290k | 1,69M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (282%) | 3,22M | 1,60M | 203k | 1,39M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (339%) | 2,63M | 1,33M | 503k | 826k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (248%) | 2,50M | 1,63M | 192k | 1,43M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (532%) | 2,30M | 1,40M | 132k | 1,27M | 2,8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (149%) | 2,15M | 906k | 106k | 800k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (203%) | 2,05M | 691k | 124k | 567k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (382%) | 1,74M | 1,11M | 124k | 985k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (435%) | 1,65M | 740k | 164k | 576k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (204%) | 1,53M | 733k | 120k | 613k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (350%) | 1,35M | 623k | 121k | 503k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (293%) | 538k | 321k | 253k | 69k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 350–400

Melhor XP segura: Ancient Scarab (1,02M). Melhor lucro seguro: Ancient Scarab (494k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Seguro (39%) | 1,02M | 523k | 29k | 494k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (19%) | 741k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (28%) | 567k | 173k | 9k | 164k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (63%) | 2,70M | 1,43M | 85k | 1,34M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (59%) | 2,14M | 1,67M | 84k | 1,58M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (59%) | 1,10M | 787k | 12k | 775k | 3,3 | Stonerefiner 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (663%) | 6,23M | 2,49M | 671k | 1,82M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (324%) | 4,23M | 2,09M | 287k | 1,81M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (244%) | 3,43M | 1,70M | 204k | 1,50M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (294%) | 2,79M | 1,41M | 490k | 923k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (215%) | 2,69M | 1,75M | 192k | 1,56M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (460%) | 2,42M | 1,47M | 129k | 1,34M | 2,8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (129%) | 2,24M | 945k | 105k | 840k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (176%) | 2,15M | 725k | 121k | 604k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (330%) | 1,89M | 1,21M | 126k | 1,08M | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (377%) | 1,73M | 775k | 160k | 615k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (177%) | 1,61M | 774k | 118k | 656k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (303%) | 1,42M | 653k | 118k | 535k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (253%) | 571k | 341k | 246k | 95k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 400–450

Melhor XP segura: Ancient Scarab (1,08M). Melhor lucro seguro: Ancient Scarab (533k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Seguro (40%) | 1,08M | 555k | 22k | 533k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (17%) | 793k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (56%) | 2,74M | 1,45M | 82k | 1,36M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (52%) | 2,21M | 1,72M | 83k | 1,64M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (52%) | 1,10M | 787k | 12k | 775k | 3,3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (294%) | 4,58M | 2,18M | 234k | 1,95M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (333%) | 4,18M | 2,10M | 206k | 1,89M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (366%) | 3,29M | 1,95M | 270k | 1,68M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (453%) | 2,79M | 1,60M | 626k | 970k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (334%) | 2,57M | 1,55M | 251k | 1,30M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (304%) | 2,16M | 1,24M | 158k | 1,08M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (469%) | 2,10M | 1,29M | 180k | 1,11M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (183%) | 1,78M | 1,21M | 156k | 1,06M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (203%) | 1,68M | 939k | 129k | 810k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (203%) | 1,42M | 930k | 133k | 797k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (133%) | 1,37M | 827k | 87k | 739k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (255%) | 367k | 221k | 97k | 124k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Ancient Scarab (1,09M). Melhor lucro seguro: Ancient Scarab (539k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (50%) | 2,83M | 1,49M | 80k | 1,41M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (47%) | 2,21M | 1,72M | 81k | 1,64M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (79%) | 1,85M | 980k | 74k | 906k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (73%) | 1,24M | 536k | 57k | 479k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 502k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (46%) | 1,17M | 841k | 13k | 828k | 3,3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (263%) | 4,74M | 2,26M | 228k | 2,03M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (297%) | 4,34M | 2,18M | 201k | 1,98M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (327%) | 3,40M | 2,02M | 262k | 1,76M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (405%) | 2,92M | 1,67M | 594k | 1,07M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (299%) | 2,68M | 1,62M | 245k | 1,37M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (272%) | 2,23M | 1,29M | 153k | 1,13M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (419%) | 2,18M | 1,34M | 175k | 1,17M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (164%) | 1,85M | 1,26M | 152k | 1,11M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (181%) | 1,75M | 975k | 125k | 850k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (182%) | 1,48M | 967k | 129k | 838k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (118%) | 1,44M | 867k | 85k | 782k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (228%) | 368k | 222k | 94k | 128k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Hero Fortress (2,50M). Melhor lucro seguro: Hero Fortress (1,26M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (38%) | 2,50M | 1,32M | 61k | 1,26M | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (37%) | 1,65M | 1,28M | 31k | 1,25M | 1,4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (72%) | 2,00M | 1,06M | 74k | 982k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (66%) | 1,27M | 548k | 55k | 494k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 525k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (42%) | 1,17M | 841k | 12k | 828k | 3,3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (238%) | 4,92M | 2,35M | 223k | 2,12M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (269%) | 4,46M | 2,24M | 196k | 2,04M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (296%) | 3,51M | 2,08M | 253k | 1,83M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (366%) | 3,03M | 1,73M | 559k | 1,18M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (270%) | 2,77M | 1,67M | 239k | 1,43M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (245%) | 2,31M | 1,33M | 148k | 1,18M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (379%) | 2,26M | 1,39M | 170k | 1,22M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (148%) | 1,92M | 1,31M | 149k | 1,16M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (164%) | 1,82M | 1,01M | 122k | 891k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (164%) | 1,53M | 1,00M | 126k | 879k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (107%) | 1,49M | 902k | 82k | 820k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (206%) | 368k | 222k | 90k | 132k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Hero Fortress (2,80M). Melhor lucro seguro: Iksupan (1,85M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (40%) | 2,80M | 1,47M | 52k | 1,42M | 4,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (38%) | 2,46M | 1,92M | 71k | 1,85M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Seguro (38%) | 1,17M | 841k | 12k | 829k | 3,3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (65%) | 2,00M | 1,06M | 69k | 987k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (60%) | 1,30M | 561k | 53k | 508k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 572k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (217%) | 5,07M | 2,42M | 218k | 2,20M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (245%) | 4,65M | 2,33M | 191k | 2,14M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (270%) | 3,60M | 2,13M | 245k | 1,89M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (334%) | 3,15M | 1,80M | 524k | 1,28M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (246%) | 2,87M | 1,74M | 234k | 1,50M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (224%) | 2,40M | 1,38M | 145k | 1,24M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (346%) | 2,34M | 1,44M | 166k | 1,27M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (135%) | 1,96M | 1,34M | 144k | 1,20M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (149%) | 1,87M | 1,04M | 118k | 925k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (150%) | 1,58M | 1,04M | 122k | 915k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (98%) | 1,57M | 947k | 80k | 867k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (188%) | 369k | 222k | 87k | 135k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Hero Fortress (2,98M). Melhor lucro seguro: Iksupan (1,85M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (38%) | 2,98M | 1,57M | 69k | 1,50M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (35%) | 2,47M | 1,92M | 69k | 1,85M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (77%) | 2,68M | 1,13M | 95k | 1,04M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (60%) | 2,00M | 1,06M | 65k | 994k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (55%) | 1,31M | 567k | 51k | 516k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 573k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (199%) | 5,16M | 2,46M | 213k | 2,25M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (226%) | 4,72M | 2,37M | 187k | 2,18M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (248%) | 3,69M | 2,19M | 240k | 1,95M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (328%) | 3,31M | 2,03M | 239k | 1,79M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (307%) | 3,26M | 1,86M | 500k | 1,36M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (227%) | 2,95M | 1,78M | 229k | 1,55M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (206%) | 2,47M | 1,42M | 142k | 1,28M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (124%) | 2,01M | 1,37M | 141k | 1,23M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (137%) | 1,92M | 1,07M | 115k | 957k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (138%) | 1,63M | 1,07M | 119k | 947k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (90%) | 1,62M | 978k | 78k | 899k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (173%) | 369k | 223k | 85k | 138k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Hero Fortress (3,01M). Melhor lucro seguro: Iksupan (1,86M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (35%) | 3,01M | 1,59M | 68k | 1,52M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (33%) | 2,47M | 1,92M | 68k | 1,86M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (71%) | 2,71M | 1,14M | 92k | 1,05M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (56%) | 2,17M | 1,15M | 67k | 1,08M | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (51%) | 1,33M | 574k | 48k | 526k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 574k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (185%) | 5,34M | 2,55M | 210k | 2,34M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (209%) | 4,81M | 2,42M | 183k | 2,23M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (230%) | 3,78M | 2,24M | 235k | 2,01M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (304%) | 3,39M | 2,09M | 235k | 1,85M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (284%) | 3,35M | 1,91M | 470k | 1,44M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (210%) | 3,02M | 1,83M | 226k | 1,60M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (191%) | 2,53M | 1,46M | 139k | 1,32M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (115%) | 2,08M | 1,42M | 140k | 1,28M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (127%) | 2,00M | 1,11M | 115k | 1,00M | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (127%) | 1,67M | 1,10M | 117k | 979k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (83%) | 1,66M | 1,01M | 77k | 928k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (160%) | 370k | 223k | 83k | 140k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Hero Fortress (3,08M). Melhor lucro seguro: Iksupan (2,08M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (33%) | 3,08M | 1,62M | 67k | 1,56M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (38%) | 2,75M | 2,14M | 64k | 2,08M | 2,6 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (66%) | 2,72M | 1,15M | 89k | 1,06M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (52%) | 2,17M | 1,15M | 63k | 1,09M | 1,1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (77%) | 1,74M | 1,05M | 75k | 973k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (47%) | 1,35M | 582k | 47k | 535k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 579k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (172%) | 5,45M | 2,60M | 205k | 2,39M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (194%) | 5,00M | 2,51M | 180k | 2,33M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (214%) | 3,85M | 2,29M | 228k | 2,06M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (265%) | 3,48M | 1,99M | 442k | 1,54M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (283%) | 3,47M | 2,14M | 228k | 1,91M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (195%) | 3,13M | 1,89M | 221k | 1,67M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (177%) | 2,62M | 1,51M | 136k | 1,37M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (107%) | 2,13M | 1,45M | 136k | 1,32M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (118%) | 2,02M | 1,12M | 109k | 1,02M | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (119%) | 1,73M | 1,13M | 114k | 1,02M | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (149%) | 370k | 223k | 80k | 143k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Hero Fortress (3,10M). Melhor lucro seguro: Iksupan (2,16M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (31%) | 3,10M | 1,63M | 66k | 1,57M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (39%) | 2,85M | 2,22M | 60k | 2,16M | 2,8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (62%) | 2,80M | 1,18M | 88k | 1,09M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (48%) | 2,18M | 1,15M | 59k | 1,09M | 1,1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (72%) | 1,78M | 1,08M | 73k | 1,00M | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (52%) | 1,55M | 755k | 53k | 702k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (161%) | 5,61M | 2,67M | 202k | 2,47M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (182%) | 5,05M | 2,54M | 176k | 2,36M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (200%) | 3,96M | 2,35M | 224k | 2,12M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (247%) | 3,56M | 2,03M | 411k | 1,62M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (264%) | 3,54M | 2,18M | 224k | 1,96M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (183%) | 3,21M | 1,94M | 218k | 1,72M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (166%) | 2,69M | 1,55M | 133k | 1,42M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (100%) | 2,19M | 1,49M | 134k | 1,36M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (111%) | 2,10M | 1,17M | 109k | 1,06M | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (111%) | 1,78M | 1,17M | 112k | 1,05M | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (139%) | 370k | 223k | 78k | 145k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Hero Fortress (3,12M). Melhor lucro seguro: Iksupan (2,19M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (29%) | 3,12M | 1,64M | 64k | 1,58M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | 2,89M | 2,25M | 58k | 2,19M | 2,8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (58%) | 2,92M | 1,23M | 87k | 1,15M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (80%) | 2,82M | 951k | 98k | 853k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (46%) | 2,38M | 1,26M | 62k | 1,20M | 1,1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (531%) | 7,99M | 5,07M | 1,74M | 3,34M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (739%) | 6,37M | 5,07M | 2,34M | 2,73M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (469%) | 5,76M | 3,52M | 966k | 2,55M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (540%) | 4,51M | 2,48M | 2,20M | 286k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 368k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (802%) | 4,38M | 2,96M | 1,42M | 1,53M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (510%) | 3,81M | 2,22M | 757k | 1,46M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (552%) | 3,35M | 1,70M | 1,64M | 63k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 194k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (495%) | 2,15M | 1,36M | 795k | 563k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (259%) | 2,06M | 332k | 189k | 144k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (662%) | 1,65M | 880k | 1,13M | -246k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Hero Fortress (3,13M). Melhor lucro seguro: Iksupan (2,24M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (27%) | 3,13M | 1,65M | 63k | 1,58M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (40%) | 2,95M | 2,30M | 85k | 2,21M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 2,24M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (55%) | 2,93M | 1,24M | 85k | 1,15M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (75%) | 2,83M | 953k | 94k | 859k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (43%) | 2,38M | 1,26M | 59k | 1,20M | 1,1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (501%) | 8,14M | 5,17M | 1,70M | 3,47M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (697%) | 6,53M | 5,20M | 2,31M | 2,88M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (443%) | 6,28M | 3,84M | 1,02M | 2,82M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (509%) | 4,63M | 2,55M | 2,17M | 376k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 423k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (756%) | 4,48M | 3,03M | 1,40M | 1,63M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (481%) | 3,90M | 2,27M | 736k | 1,54M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (521%) | 3,43M | 1,74M | 1,61M | 133k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 232k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (466%) | 2,21M | 1,40M | 778k | 617k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (244%) | 2,11M | 340k | 185k | 155k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (624%) | 1,69M | 902k | 1,11M | -204k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Hero Fortress (3,38M). Melhor lucro seguro: Iksupan (2,42M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (26%) | 3,38M | 1,78M | 69k | 1,71M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (38%) | 3,19M | 2,48M | 62k | 2,42M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (52%) | 3,09M | 1,31M | 88k | 1,22M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (71%) | 3,00M | 1,01M | 97k | 913k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (41%) | 2,44M | 1,29M | 58k | 1,23M | 1,1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (474%) | 8,46M | 5,37M | 1,72M | 3,65M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (659%) | 6,74M | 5,36M | 2,31M | 3,05M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (419%) | 6,50M | 3,97M | 1,02M | 2,95M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (481%) | 4,75M | 2,61M | 2,15M | 462k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (715%) | 4,61M | 3,12M | 1,39M | 1,73M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (454%) | 4,02M | 2,34M | 729k | 1,62M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (492%) | 3,53M | 1,79M | 1,59M | 197k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 271k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (441%) | 2,26M | 1,43M | 754k | 672k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (231%) | 2,17M | 351k | 183k | 168k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (590%) | 1,73M | 925k | 1,09M | -162k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Hero Fortress (3,38M). Melhor lucro seguro: Iksupan (2,42M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (24%) | 3,38M | 1,78M | 69k | 1,72M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | 3,19M | 2,48M | 61k | 2,42M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Seguro (38%) | 2,44M | 1,29M | 56k | 1,23M | 1,1 | Gazer Spectre 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (49%) | 3,11M | 1,31M | 86k | 1,23M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (67%) | 3,00M | 1,01M | 94k | 916k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (449%) | 8,64M | 5,49M | 1,70M | 3,79M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (625%) | 6,89M | 5,48M | 2,28M | 3,20M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (398%) | 6,64M | 4,06M | 993k | 3,07M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (457%) | 4,89M | 2,69M | 2,14M | 549k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (678%) | 4,72M | 3,19M | 1,37M | 1,82M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (431%) | 4,12M | 2,40M | 709k | 1,69M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (467%) | 3,61M | 1,83M | 1,57M | 265k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 310k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (418%) | 2,32M | 1,47M | 738k | 728k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (219%) | 2,23M | 359k | 180k | 179k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (560%) | 1,78M | 949k | 1,07M | -122k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Hero Fortress (3,39M). Melhor lucro seguro: Iksupan (2,46M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (23%) | 3,39M | 1,79M | 68k | 1,72M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | 3,24M | 2,52M | 93k | 2,43M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 2,46M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (57%) | 4,30M | 1,81M | 130k | 1,68M | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (78%) | 3,95M | 2,57M | 151k | 2,41M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (64%) | 3,09M | 1,04M | 92k | 951k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (427%) | 8,82M | 5,60M | 1,67M | 3,93M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (594%) | 7,04M | 5,60M | 2,24M | 3,35M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (378%) | 6,80M | 4,16M | 969k | 3,19M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (434%) | 4,99M | 2,75M | 2,11M | 639k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (645%) | 4,83M | 3,27M | 1,35M | 1,92M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (410%) | 4,23M | 2,46M | 693k | 1,77M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (444%) | 3,69M | 1,87M | 1,54M | 336k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (398%) | 2,38M | 1,50M | 718k | 784k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (208%) | 2,26M | 365k | 176k | 190k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (533%) | 1,82M | 970k | 1,05M | -78k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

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
