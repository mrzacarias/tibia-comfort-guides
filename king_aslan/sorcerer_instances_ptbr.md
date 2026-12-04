# Hunts instanciadas do King Aslan: sorcerer (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um sorcerer solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para sorcerer e calibrado com uma hunt testada (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o sorcerer típico aguenta com segurança: 50: nenhuma segura; 100: nenhuma segura; 150: 303k (Cyclop Edron); 200: 572k (Ravenous Lava Lurker); 250: 621k (Ravenous Lava Lurker); 300: 679k (Ravenous Lava Lurker); 400: 1,03M (Ancient Scarab); 500: 2,39M (Hero Fortress); 600: 2,84M (Hero Fortress); 800: 2,97M (Hero Fortress); 1000: 3,24M (Hero Fortress).
- **Perigo:** um sorcerer tem mais ou menos um terço da vida de um knight, então a maioria das instâncias fica **Difícil** (a pior rodada tira de 40% a 80% da sua vida) ou **Mortal** até o level 300 ou mais. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O Perigo é cauteloso para sorcerer: o sorcerer testado caçou a instância de Heroes nos levels 214 a 225, onde ela aparece como Mortal (83%). O Mana Buffer do 15.25 (um golpe que te mataria gasta mana no lugar, 10 de mana por ponto de dano) é um último socorro; os números não contam com ele.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: Death Echo (`exevo mort ora`, a partir do level 120) > Avalanche rune. Abaixo do 120, só Avalanche.
  - Oito ou mais: Hell's Core (`exevo gran mas flam`) primeiro. Os números só dão ele às puxadas de 8 monstros.
  - Um monstro: Ice Strike (`exori frigo`).
  - Stance: Master of Decay. Um Hell's Core logo depois do Death Echo dá dano de death.
  - Cura: `exura` com 90% de vida, `exura gran` com 70%, `exura vita` com 40%, strong health potion com 50%, great mana potion com 70% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**. As Avalanche runes contam como supplies (64 gold cada).
- **Os tiros de staff e wand dão mana desde o 15.25** (uns 32k de mana por hora com uma dream blossom staff), então os supplies de um sorcerer ficam bem abaixo dos de um knight na mesma instância.
- **O Magic Shield (`utamo vita`) não está no macro nem nos números.**
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 3,15 vezes mais devagar que um sorcerer testado (duas hunts de Heroes, levels 214 a 225, magic level 83; o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia), então kills, XP, loot e supplies por hora são 3,15 vezes os do modelo, até onde o respawn deixa. As lutas do modelo também duram cerca do dobro por kill das reais, então ele gastou bem mais supplies por kill que as hunts (115 gold contra 48): os supplies ficam em 41%.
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
- **Hero Fortress** (a instância de Heroes), level 214 a uns 218, magic level 83, 9,6 minutos, dezembro de 2026: 262 kills (Hero 106, Vicious Squire 96, Renegade Knight 35, Vile Grandmaster 23, Lich 2) = 1.643 por hora, **1,83M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki, com 54 pontos de diferença), 82k de supplies e 260k de cura por hora; o loot valeu 98k em preço de NPC (uns 610k por hora; o Hunt Analyser disse 819k com os preços dele). Isso é 1,6 vez o valor nas taxas de drop do Global: itens raros de crown balançam uma amostra de 10 minutos, então o guia mantém o 2× do King Aslan. O modelo antes da calibração, no 216 (meio da hunt) com magic level 83: 541 kills, 590k de Raw XP por hora, 116 gold de supplies por kill (a hunt: 50), dano recebido de 573k por hora depois do fator de ritmo (a cura da hunt: 260k). Jogada em meio box encostado numa parede, sem imbuements, sem Magic Shield.
- **Hero Fortress de novo**, o mesmo sorcerer logo depois, level ~218 a ~225, 11,8 minutos: 345 kills (Hero 144, Vicious Squire 126, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1.762 por hora, **1,96M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 81k de supplies e 298k de cura por hora; o loot valeu 161k em preço de NPC (uns 820k por hora), 2,0 vezes o valor nas taxas de drop do Global. O modelo antes da calibração, no 221: 543 kills, 115 gold de supplies por kill (a hunt: 46). As duas hunts definem o fator 3,15 e o corte nos supplies.
- Para comparar, um knight level 235 na mesma instância fez 1.526 kills e 1,70M de Raw XP por hora, com 234k de supplies (o guia de knight).

## Levels 50–100

Nenhuma instância é segura para o sorcerer típico no 50; a menos perigosa: Cyclop Edron (72% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Difícil (72%) | 230k | 70k | 17k | 53k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Mortal (2113%) | 1,42M | 880k | 450k | 430k | 4,0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Mortal (288%) | 885k | 467k | 159k | 308k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Mortal (99%) | 607k | 0 | 59k | -59k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Mortal (197%) | 548k | 281k | 56k | 225k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Mortal (330%) | 540k | 388k | 42k | 346k | 3,3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Mortal (524%) | 435k | 230k | 215k | 15k | 1,1 | Gazer Spectre 100% |

## Levels 100–150

Nenhuma instância é segura para o sorcerer típico no 100; a menos perigosa: Cyclop Edron (41% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Difícil (58%) | 287k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Difícil (41%) | 263k | 80k | 0 | 80k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 0 | Mortal (1243%) | 2,14M | 1,33M | 235k | 1,09M | 4,0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Mortal (167%) | 1,27M | 669k | 94k | 575k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Mortal (308%) | 1,02M | 538k | 134k | 405k | 1,1 | Gazer Spectre 100% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Mortal (191%) | 672k | 483k | 15k | 468k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Mortal (121%) | 664k | 340k | 27k | 313k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Melhor XP segura: Cyclop Edron (303k). Melhor lucro seguro: Cyclop Edron (92k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (29%) | 303k | 92k | 0 | 92k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Difícil (41%) | 440k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (652%) | 2,39M | 1,29M | 275k | 1,02M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (540%) | 1,90M | 1,42M | 194k | 1,23M | 2,9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (1010%) | 1,70M | 512k | 461k | 51k | 2,7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Mortal (189%) | 695k | 300k | 48k | 252k | 2,7 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 200–250

Melhor XP segura: Ravenous Lava Lurker (572k). Melhor lucro seguro: Cyclop Edron (127k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (31%) | 572k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (40%) | 440k | 134k | 7k | 127k | 2,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Difícil (75%) | 905k | 463k | 24k | 440k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (491%) | 2,73M | 1,47M | 248k | 1,23M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (418%) | 2,18M | 1,63M | 178k | 1,45M | 2,9 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (782%) | 1,99M | 599k | 358k | 241k | 2,7 | Burster Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Mortal (155%) | 1,03M | 443k | 68k | 375k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |

## Levels 250–300

Melhor XP segura: Ravenous Lava Lurker (621k). Melhor lucro seguro: Cyclop Edron (142k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (26%) | 621k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (39%) | 476k | 145k | 7k | 138k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (74%) | 2,03M | 1,07M | 69k | 1,00M | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Difícil (61%) | 936k | 479k | 19k | 460k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (908%) | 5,47M | 2,19M | 735k | 1,45M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (443%) | 3,67M | 1,82M | 301k | 1,52M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (334%) | 3,00M | 1,49M | 213k | 1,28M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (402%) | 2,43M | 1,23M | 551k | 677k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (629%) | 2,09M | 1,27M | 136k | 1,13M | 2,8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (177%) | 1,94M | 822k | 109k | 713k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Mortal (81%) | 1,91M | 1,49M | 82k | 1,41M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (282%) | 1,87M | 1,22M | 181k | 1,04M | 2,0 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (241%) | 1,86M | 626k | 127k | 499k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (452%) | 1,60M | 1,02M | 125k | 896k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (516%) | 1,50M | 672k | 170k | 502k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (242%) | 1,41M | 679k | 126k | 552k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (415%) | 1,24M | 570k | 125k | 444k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (346%) | 480k | 287k | 261k | 26k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 300–350

Melhor XP segura: Ravenous Lava Lurker (679k). Melhor lucro seguro: Cyclop Edron (143k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (22%) | 679k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (33%) | 477k | 146k | 6k | 140k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (71%) | 2,35M | 1,24M | 59k | 1,18M | 4,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (69%) | 1,93M | 1,51M | 80k | 1,42M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (68%) | 961k | 690k | 8k | 682k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Difícil (52%) | 940k | 481k | 18k | 464k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (767%) | 5,72M | 2,29M | 704k | 1,58M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (374%) | 3,82M | 1,89M | 291k | 1,60M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (282%) | 3,07M | 1,53M | 204k | 1,32M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (339%) | 2,51M | 1,27M | 505k | 764k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (248%) | 2,39M | 1,55M | 193k | 1,36M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (532%) | 2,20M | 1,34M | 132k | 1,20M | 2,8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (149%) | 2,05M | 865k | 106k | 759k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (203%) | 1,96M | 659k | 124k | 535k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (382%) | 1,66M | 1,06M | 124k | 934k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (435%) | 1,58M | 707k | 165k | 542k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (204%) | 1,46M | 700k | 120k | 579k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (350%) | 1,29M | 595k | 121k | 474k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (293%) | 514k | 307k | 254k | 53k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 350–400

Melhor XP segura: Ancient Scarab (975k). Melhor lucro seguro: Ancient Scarab (470k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Seguro (39%) | 975k | 500k | 29k | 470k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (19%) | 708k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 0 | Seguro (28%) | 541k | 165k | 9k | 156k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (63%) | 2,58M | 1,36M | 85k | 1,28M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (59%) | 2,04M | 1,59M | 84k | 1,51M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (59%) | 1,05M | 755k | 12k | 742k | 3,3 | Stonerefiner 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (663%) | 5,95M | 2,38M | 673k | 1,70M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (324%) | 4,04M | 2,00M | 288k | 1,71M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (244%) | 3,27M | 1,63M | 204k | 1,42M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (294%) | 2,67M | 1,35M | 491k | 857k | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (215%) | 2,57M | 1,67M | 193k | 1,48M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (460%) | 2,31M | 1,41M | 130k | 1,28M | 2,8 | Demon Outcast 51%, Dark Torturer 24%, Energy Elemental 12% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (129%) | 2,14M | 903k | 106k | 797k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (176%) | 2,05M | 692k | 122k | 570k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (330%) | 1,81M | 1,15M | 127k | 1,03M | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (377%) | 1,65M | 740k | 161k | 580k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (177%) | 1,54M | 739k | 118k | 621k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (303%) | 1,35M | 623k | 118k | 505k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (253%) | 545k | 326k | 247k | 79k | 1,8 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 37% do dano de death e ice: magias de fire ou energy servem melhor |

## Levels 400–450

Melhor XP segura: Ancient Scarab (1,03M). Melhor lucro seguro: Ancient Scarab (508k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 0 | Seguro (40%) | 1,03M | 530k | 22k | 508k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 0 | Seguro (17%) | 757k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (56%) | 2,62M | 1,38M | 82k | 1,30M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (52%) | 2,11M | 1,64M | 83k | 1,56M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (52%) | 1,05M | 755k | 12k | 742k | 3,3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (294%) | 4,37M | 2,08M | 235k | 1,85M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (333%) | 3,99M | 2,00M | 207k | 1,80M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (366%) | 3,14M | 1,86M | 271k | 1,59M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (453%) | 2,67M | 1,52M | 628k | 895k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (334%) | 2,45M | 1,48M | 252k | 1,23M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (304%) | 2,06M | 1,19M | 159k | 1,03M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (469%) | 2,00M | 1,23M | 181k | 1,05M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (183%) | 1,70M | 1,16M | 156k | 1,00M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (203%) | 1,61M | 896k | 129k | 767k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (203%) | 1,36M | 888k | 134k | 754k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (133%) | 1,31M | 789k | 87k | 702k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (255%) | 351k | 211k | 98k | 114k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Ancient Scarab (1,04M). Melhor lucro seguro: Ancient Scarab (514k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Difícil (50%) | 2,70M | 1,42M | 80k | 1,35M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (47%) | 2,11M | 1,64M | 81k | 1,56M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (79%) | 1,77M | 935k | 74k | 861k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (73%) | 1,19M | 512k | 57k | 455k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 478k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (46%) | 1,12M | 808k | 13k | 795k | 3,3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (263%) | 4,53M | 2,16M | 229k | 1,93M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (297%) | 4,14M | 2,08M | 202k | 1,88M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (327%) | 3,25M | 1,93M | 262k | 1,66M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (405%) | 2,79M | 1,59M | 596k | 995k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (299%) | 2,56M | 1,55M | 246k | 1,30M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (272%) | 2,13M | 1,23M | 154k | 1,07M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (419%) | 2,08M | 1,28M | 176k | 1,11M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (164%) | 1,76M | 1,20M | 153k | 1,05M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (181%) | 1,67M | 930k | 125k | 805k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (182%) | 1,41M | 923k | 130k | 794k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (118%) | 1,37M | 828k | 85k | 743k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (228%) | 351k | 212k | 94k | 118k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Hero Fortress (2,39M). Melhor lucro seguro: Hero Fortress (1,20M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (38%) | 2,39M | 1,26M | 62k | 1,20M | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (37%) | 1,57M | 1,22M | 31k | 1,19M | 1,4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (72%) | 1,91M | 1,01M | 75k | 933k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (66%) | 1,21M | 523k | 55k | 469k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 500k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Difícil (42%) | 1,12M | 808k | 12k | 795k | 3,3 | Stonerefiner 100% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (238%) | 4,70M | 2,24M | 224k | 2,01M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (269%) | 4,26M | 2,14M | 196k | 1,94M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (296%) | 3,35M | 1,98M | 254k | 1,73M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (366%) | 2,90M | 1,65M | 561k | 1,09M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (270%) | 2,64M | 1,60M | 239k | 1,36M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (245%) | 2,20M | 1,27M | 149k | 1,12M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (379%) | 2,16M | 1,33M | 171k | 1,16M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (148%) | 1,83M | 1,25M | 149k | 1,10M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (164%) | 1,73M | 967k | 122k | 845k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (164%) | 1,46M | 959k | 127k | 833k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (107%) | 1,43M | 861k | 82k | 778k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (206%) | 352k | 212k | 91k | 121k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Hero Fortress (2,67M). Melhor lucro seguro: Iksupan (1,76M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (40%) | 2,67M | 1,41M | 53k | 1,35M | 4,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (38%) | 2,35M | 1,83M | 71k | 1,76M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 0 | Seguro (38%) | 1,12M | 808k | 12k | 795k | 3,3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (65%) | 1,91M | 1,01M | 70k | 938k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (60%) | 1,24M | 536k | 53k | 482k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 547k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (217%) | 4,84M | 2,31M | 218k | 2,09M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (245%) | 4,44M | 2,23M | 192k | 2,03M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (270%) | 3,43M | 2,04M | 246k | 1,79M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (334%) | 3,01M | 1,72M | 526k | 1,19M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (246%) | 2,74M | 1,66M | 235k | 1,42M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (224%) | 2,30M | 1,32M | 146k | 1,18M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (346%) | 2,23M | 1,37M | 166k | 1,21M | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (135%) | 1,87M | 1,28M | 144k | 1,13M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (149%) | 1,78M | 996k | 118k | 878k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (150%) | 1,51M | 990k | 122k | 867k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (98%) | 1,50M | 904k | 81k | 823k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (188%) | 352k | 212k | 87k | 125k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Hero Fortress (2,84M). Melhor lucro seguro: Iksupan (1,77M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (38%) | 2,84M | 1,50M | 69k | 1,43M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (35%) | 2,36M | 1,84M | 69k | 1,77M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (77%) | 2,56M | 1,08M | 96k | 984k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (60%) | 1,91M | 1,01M | 65k | 946k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (55%) | 1,25M | 541k | 51k | 490k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 548k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (199%) | 4,93M | 2,35M | 213k | 2,13M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (226%) | 4,51M | 2,26M | 188k | 2,08M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (248%) | 3,52M | 2,09M | 241k | 1,85M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (328%) | 3,16M | 1,94M | 240k | 1,70M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (307%) | 3,11M | 1,78M | 502k | 1,28M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (227%) | 2,81M | 1,70M | 230k | 1,47M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (206%) | 2,35M | 1,36M | 142k | 1,21M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (124%) | 1,92M | 1,31M | 141k | 1,17M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (137%) | 1,83M | 1,02M | 116k | 908k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (138%) | 1,55M | 1,02M | 120k | 899k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (90%) | 1,55M | 933k | 79k | 854k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (173%) | 353k | 212k | 85k | 127k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Hero Fortress (2,87M). Melhor lucro seguro: Iksupan (1,77M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (35%) | 2,87M | 1,51M | 68k | 1,45M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (33%) | 2,36M | 1,84M | 68k | 1,77M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (71%) | 2,58M | 1,09M | 93k | 998k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (56%) | 2,08M | 1,10M | 67k | 1,03M | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (51%) | 1,27M | 548k | 48k | 500k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 549k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (185%) | 5,10M | 2,43M | 211k | 2,22M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (209%) | 4,59M | 2,31M | 184k | 2,12M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (230%) | 3,61M | 2,14M | 236k | 1,90M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (304%) | 3,24M | 1,99M | 236k | 1,75M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (284%) | 3,19M | 1,82M | 472k | 1,35M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (210%) | 2,89M | 1,74M | 226k | 1,52M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (191%) | 2,41M | 1,39M | 139k | 1,25M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (115%) | 1,99M | 1,35M | 141k | 1,21M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (127%) | 1,91M | 1,06M | 115k | 949k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (127%) | 1,60M | 1,05M | 117k | 928k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (83%) | 1,59M | 959k | 77k | 883k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (160%) | 353k | 213k | 83k | 130k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Hero Fortress (2,94M). Melhor lucro seguro: Iksupan (1,98M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (33%) | 2,94M | 1,55M | 68k | 1,48M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (38%) | 2,62M | 2,04M | 64k | 1,98M | 2,6 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (66%) | 2,60M | 1,10M | 90k | 1,01M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (52%) | 2,08M | 1,10M | 63k | 1,03M | 1,1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (77%) | 1,66M | 1,00M | 75k | 925k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (47%) | 1,29M | 555k | 47k | 508k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 554k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (172%) | 5,20M | 2,48M | 206k | 2,27M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (194%) | 4,77M | 2,39M | 180k | 2,21M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (214%) | 3,68M | 2,18M | 229k | 1,95M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (265%) | 3,32M | 1,90M | 444k | 1,45M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (283%) | 3,31M | 2,04M | 229k | 1,81M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (195%) | 2,99M | 1,81M | 222k | 1,58M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (177%) | 2,50M | 1,44M | 136k | 1,30M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (107%) | 2,03M | 1,39M | 137k | 1,25M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (118%) | 1,92M | 1,07M | 109k | 964k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (119%) | 1,65M | 1,08M | 114k | 966k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (149%) | 353k | 213k | 80k | 132k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Hero Fortress (2,96M). Melhor lucro seguro: Iksupan (2,06M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (31%) | 2,96M | 1,56M | 66k | 1,49M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (39%) | 2,72M | 2,12M | 61k | 2,06M | 2,8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (62%) | 2,67M | 1,13M | 89k | 1,04M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (48%) | 2,08M | 1,10M | 59k | 1,04M | 1,1 | Gazer Spectre 100% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (72%) | 1,70M | 1,03M | 74k | 954k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (52%) | 1,52M | 741k | 55k | 686k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (161%) | 5,36M | 2,55M | 202k | 2,35M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (182%) | 4,82M | 2,42M | 176k | 2,24M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (200%) | 3,78M | 2,24M | 225k | 2,01M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (247%) | 3,39M | 1,94M | 412k | 1,53M | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (264%) | 3,38M | 2,08M | 224k | 1,86M | 2,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (183%) | 3,06M | 1,85M | 218k | 1,63M | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (166%) | 2,57M | 1,48M | 134k | 1,35M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (100%) | 2,09M | 1,43M | 134k | 1,29M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (111%) | 2,00M | 1,12M | 109k | 1,01M | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (111%) | 1,70M | 1,11M | 113k | 1,00M | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (139%) | 354k | 213k | 79k | 135k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe só 50% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Hero Fortress (2,97M). Melhor lucro seguro: Iksupan (2,09M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (29%) | 2,97M | 1,57M | 65k | 1,50M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | 2,76M | 2,15M | 58k | 2,09M | 2,8 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (58%) | 2,78M | 1,18M | 87k | 1,09M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (80%) | 2,69M | 908k | 98k | 810k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (46%) | 2,28M | 1,20M | 62k | 1,14M | 1,1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (531%) | 7,63M | 4,84M | 1,74M | 3,10M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (739%) | 6,08M | 4,84M | 2,35M | 2,49M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (469%) | 5,50M | 3,36M | 970k | 2,39M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (540%) | 4,31M | 2,37M | 2,20M | 166k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 301k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (802%) | 4,18M | 2,82M | 1,43M | 1,40M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (510%) | 3,63M | 2,12M | 760k | 1,36M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (552%) | 3,20M | 1,62M | 1,64M | -20k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 159k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (495%) | 2,05M | 1,30M | 798k | 498k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (259%) | 1,97M | 317k | 189k | 128k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (662%) | 1,58M | 840k | 1,13M | -290k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Hero Fortress (2,98M). Melhor lucro seguro: Iksupan (2,13M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (27%) | 2,98M | 1,57M | 64k | 1,51M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (40%) | 2,82M | 2,19M | 85k | 2,11M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 2,13M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (55%) | 2,80M | 1,18M | 85k | 1,10M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (75%) | 2,70M | 910k | 94k | 816k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (43%) | 2,28M | 1,20M | 59k | 1,14M | 1,1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (501%) | 7,77M | 4,93M | 1,71M | 3,23M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (697%) | 6,24M | 4,96M | 2,32M | 2,64M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (443%) | 6,00M | 3,67M | 1,03M | 2,64M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (509%) | 4,42M | 2,43M | 2,18M | 253k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 355k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (756%) | 4,28M | 2,89M | 1,40M | 1,49M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (481%) | 3,72M | 2,17M | 738k | 1,43M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (521%) | 3,27M | 1,66M | 1,61M | 49k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 197k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (466%) | 2,11M | 1,33M | 781k | 551k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (244%) | 2,01M | 325k | 186k | 139k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (624%) | 1,62M | 861k | 1,11M | -249k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Hero Fortress (3,22M). Melhor lucro seguro: Iksupan (2,31M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (26%) | 3,22M | 1,70M | 70k | 1,63M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (38%) | 3,05M | 2,37M | 63k | 2,31M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (52%) | 2,95M | 1,25M | 88k | 1,16M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (71%) | 2,86M | 964k | 97k | 867k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Difícil (41%) | 2,32M | 1,23M | 59k | 1,17M | 1,1 | Gazer Spectre 100% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (474%) | 8,07M | 5,13M | 1,73M | 3,40M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (659%) | 6,44M | 5,12M | 2,32M | 2,80M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (419%) | 6,20M | 3,79M | 1,02M | 2,77M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (481%) | 4,53M | 2,49M | 2,16M | 336k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 410k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (715%) | 4,40M | 2,97M | 1,39M | 1,58M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (454%) | 3,84M | 2,24M | 732k | 1,51M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (492%) | 3,37M | 1,71M | 1,60M | 110k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 234k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (441%) | 2,16M | 1,36M | 757k | 604k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (231%) | 2,07M | 335k | 184k | 151k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (590%) | 1,66M | 883k | 1,09M | -208k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Hero Fortress (3,23M). Melhor lucro seguro: Iksupan (2,31M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (24%) | 3,23M | 1,70M | 69k | 1,63M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | 3,05M | 2,37M | 62k | 2,31M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 0 | Seguro (38%) | 2,32M | 1,23M | 56k | 1,17M | 1,1 | Gazer Spectre 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (49%) | 2,97M | 1,25M | 86k | 1,17M | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (67%) | 2,86M | 964k | 95k | 869k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (449%) | 8,25M | 5,24M | 1,70M | 3,53M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (625%) | 6,57M | 5,23M | 2,29M | 2,94M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (398%) | 6,34M | 3,88M | 997k | 2,88M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (457%) | 4,67M | 2,57M | 2,15M | 419k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: 463k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (678%) | 4,51M | 3,05M | 1,37M | 1,68M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (431%) | 3,93M | 2,29M | 711k | 1,58M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (467%) | 3,45M | 1,75M | 1,57M | 176k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 273k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (418%) | 2,22M | 1,40M | 741k | 659k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (219%) | 2,13M | 343k | 181k | 162k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (560%) | 1,70M | 906k | 1,07M | -169k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Hero Fortress (3,24M). Melhor lucro seguro: Iksupan (2,34M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 0 | Seguro (23%) | 3,24M | 1,71M | 68k | 1,64M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | 3,09M | 2,41M | 93k | 2,31M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23%; mais lucro com puxadas de até 6: 2,34M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (57%) | 4,10M | 1,73M | 130k | 1,60M | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (78%) | 3,77M | 2,45M | 152k | 2,30M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (64%) | 2,95M | 995k | 92k | 903k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (427%) | 8,42M | 5,35M | 1,68M | 3,67M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (594%) | 6,72M | 5,34M | 2,25M | 3,09M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (378%) | 6,49M | 3,97M | 973k | 2,99M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (434%) | 4,77M | 2,62M | 2,12M | 507k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (645%) | 4,61M | 3,12M | 1,35M | 1,77M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (410%) | 4,03M | 2,35M | 695k | 1,66M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (444%) | 3,52M | 1,79M | 1,54M | 245k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: 310k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (398%) | 2,27M | 1,43M | 721k | 713k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (208%) | 2,16M | 349k | 176k | 172k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (533%) | 1,74M | 926k | 1,05M | -126k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe só 54% do dano de death e ice: magias de fire ou energy servem melhor |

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
