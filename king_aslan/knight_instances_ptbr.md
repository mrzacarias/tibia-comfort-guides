# Hunts instanciadas do King Aslan: knight (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um knight solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos de knight](../README.md). Nada aqui foi testado ainda: anote suas hunts e os números podem ser corrigidos.

## Resumo
- Melhor XP crua por hora entre as instâncias que o knight típico aguenta com segurança: 50: 72k (Cyclop Edron); 100: 260k (Ravenous Lava Lurker); 150: nenhuma segura; 200: nenhuma segura; 250: 686k (Iksupan); 300: 712k (Iksupan); 400: nenhuma segura; 500: 1,14M (Energy Library); 600: 1,20M (Energy Library); 800: nenhuma segura; 1000: nenhuma segura.
- **Perigo:** muitas instâncias batem mais forte do que o knight típico da faixa aguenta. Elas continuam nas tabelas, marcadas como **Difícil** ou **Mortal**: um set melhor, imbuements de proteção, mais levels ou um time resolvem.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: `exori gran` > `exori scu` > `exori min`. Abaixo do level 90 (sem `exori gran` ainda) o `exori` entra no lugar.
  - Um monstro: `exori ico scu` > `exori gran ico`.
  - Cura: `exura ico` com 90% de vida, `exura gran ico` com 70%, great health potion com 50%, great mana potion com 60% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h.
- **XP crua** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é o knight típico dos guias públicos: o equipamento e a curva de skill deles abaixo do level 500, e a partir do 500 um knight 500+ comprado, com espada elemental escolhida para os monstros. Kit: Basic Vampirism e dois Basic Voids (capacete e arma). Roda do Destino: augment I do Front Sweep a partir do 100, Combat Mastery a partir do 300.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn voltando como no Global. A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é a pior rodada: a puxada do percentil 90 com o ataque mais forte de cada monstro caindo nos mesmos 2 segundos, como parte da sua vida. **Seguro** é até 40% (o limite dos guias públicos), **Difícil** até 80%, **Mortal** acima disso. É um número cauteloso: rodadas reais raramente juntam todos os ataques.
- Cada faixa mostra as instâncias da faixa de level dela, no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O knight típico não tem nenhuma das defesas de fim de jogo (perks de defesa da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## As faixas de level
- Levels 0–150: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- Levels 150–250: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- Levels 250–400: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- Levels 400–800: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- Levels 800+: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Levels 50–100 (instâncias de 0–150)

Melhor XP segura: Cyclop Edron (72k). Melhor lucro seguro: Cyclop Edron (-2k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | Seguro (27%) | 72k | 11k | 13k | -2k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | Difícil (45%) | 165k | 0 | 55k | -55k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | Mortal (1064%) | 359k | 111k | 462k | -351k | 4,0 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | Mortal (124%) | 201k | 53k | 129k | -76k | 3,1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | Mortal (165%) | 167k | 60k | 33k | 27k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | Mortal (101%) | 162k | 42k | 61k | -20k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

Sem números aqui: Gazer Spectre.

## Levels 100–150 (instâncias de 0–150)

Melhor XP segura: Ravenous Lava Lurker (260k). Melhor lucro seguro: Cyclop Edron (-2k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | Seguro (21%) | 260k | 0 | 30k | -30k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | Seguro (29%) | 117k | 18k | 31k | -13k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | Difícil (66%) | 481k | 127k | 141k | -15k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | Difícil (57%) | 232k | 59k | 65k | -5k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | Difícil (78%) | 228k | 82k | 42k | 40k | 3,3 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | Mortal (532%) | 868k | 269k | 485k | -217k | 4,3 | Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -183k/h |

Sem números aqui: Gazer Spectre.

## Levels 150–200 (instâncias de 150–250)

Nenhuma instância é segura para o knight típico no 150; a menos perigosa: West Oramond (79% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | Difícil (79%) | 383k | 83k | 92k | -9k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 17k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | Mortal (198%) | 711k | 266k | 296k | -30k | 3,1 | Werelion 51%, Werelioness 49%; mais lucro um grupo por vez: 1k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | Mortal (221%) | 407k | 110k | 455k | -346k | 2,9 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -192k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250 (instâncias de 150–250)

Nenhuma instância é segura para o knight típico no 200; a menos perigosa: West Oramond (59% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | Difícil (59%) | 432k | 93k | 86k | 8k | 3,3 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro um grupo por vez: 30k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | Mortal (148%) | 795k | 298k | 273k | 24k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | Mortal (166%) | 472k | 127k | 442k | -315k | 2,9 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -171k/h |

Sem números aqui: Burster Spectre.

## Levels 250–300 (instâncias de 250–400)

Melhor XP segura: Iksupan (686k). Melhor lucro seguro: Iksupan (139k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | Seguro (40%) | 686k | 267k | 128k | 139k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | Difícil (59%) | 720k | 152k | 136k | 16k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | Mortal (320%) | 1,83M | 365k | 1,12M | -755k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -555k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | Mortal (157%) | 1,36M | 337k | 563k | -226k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; mais lucro um grupo por vez: -162k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | Mortal (113%) | 942k | 234k | 373k | -139k | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7%; mais lucro um grupo por vez: -65k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | Mortal (95%) | 797k | 259k | 322k | -63k | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7%; mais lucro um grupo por vez: 14k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | Mortal (256%) | 707k | 215k | 301k | -86k | 2,8 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Mortal (156%) | 704k | 225k | 168k | 57k | 1,7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | Mortal (143%) | 663k | 168k | 897k | -729k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -348k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Mortal (128%) | 603k | 181k | 267k | -85k | 1,8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | Mortal (86%) | 555k | 94k | 254k | -160k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | Mortal (89%) | 411k | 99k | 255k | -156k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | Mortal (176%) | 409k | 92k | 314k | -223k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | Mortal (137%) | 111k | 28k | 566k | -538k | 2,0 | Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; recebe 43% do dano físico: uma arma elemental ajuda |

## Levels 300–350 (instâncias de 250–400)

Melhor XP segura: Iksupan (712k). Melhor lucro seguro: Iksupan (161k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | Seguro (33%) | 712k | 277k | 116k | 161k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | Difícil (59%) | 1,12M | 237k | 202k | 35k | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | Difícil (79%) | 870k | 283k | 297k | -14k | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7%; mais lucro um grupo por vez: 40k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | Difícil (72%) | 617k | 104k | 237k | -133k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | Difícil (74%) | 461k | 111k | 238k | -127k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | Mortal (266%) | 1,96M | 391k | 1,07M | -680k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -507k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | Mortal (131%) | 1,49M | 369k | 537k | -168k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; mais lucro um grupo por vez: -115k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | Mortal (223%) | 1,42M | 433k | 511k | -78k | 3,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro um grupo por vez: -50k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | Mortal (94%) | 1,04M | 258k | 349k | -92k | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7%; mais lucro um grupo por vez: -31k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Mortal (130%) | 760k | 243k | 148k | 95k | 1,7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | Mortal (119%) | 727k | 184k | 870k | -686k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -327k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Mortal (106%) | 669k | 201k | 251k | -49k | 1,8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | Mortal (147%) | 452k | 101k | 299k | -197k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | Mortal (107%) | 12k | 3k | 125k | -122k | 2,0 | Gazer Spectre 47%, Ripper Spectre 26%, Arachnophobica 20%; recebe 36% do dano físico: uma arma elemental ajuda |

## Levels 350–400 (instâncias de 250–400)

Melhor XP segura: Iksupan (789k). Melhor lucro seguro: Iksupan (190k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | Seguro (28%) | 789k | 307k | 117k | 190k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | Difícil (51%) | 1,20M | 253k | 197k | 56k | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | Difícil (68%) | 951k | 309k | 292k | 17k | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7%; mais lucro um grupo por vez: 59k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | Difícil (61%) | 657k | 111k | 226k | -115k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | Difícil (64%) | 502k | 120k | 230k | -110k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | Mortal (228%) | 2,11M | 422k | 1,07M | -646k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -477k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | Mortal (112%) | 1,61M | 399k | 535k | -136k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; mais lucro um grupo por vez: -88k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | Mortal (191%) | 1,53M | 467k | 507k | -40k | 3,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | Mortal (81%) | 1,10M | 273k | 339k | -66k | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7%; mais lucro um grupo por vez: -12k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Mortal (112%) | 841k | 269k | 150k | 119k | 1,7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | Mortal (102%) | 789k | 199k | 876k | -677k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -316k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | Mortal (91%) | 718k | 216k | 242k | -26k | 1,8 | Undead Dragon 30%, Nightmare 22%, Dark Torturer 19% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | Mortal (126%) | 486k | 109k | 292k | -183k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | Mortal (118%) | 54k | 13k | 636k | -622k | 2,8 | Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 19%; recebe 33% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -548k/h |

## Levels 400–450 (instâncias de 400–800)

Nenhuma instância é segura para o knight típico no 400; a menos perigosa: Energy Library (43% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Difícil (69%) | 847k | 289k | 472k | -183k | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: -66k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Difícil (43%) | 571k | 172k | 142k | 31k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Difícil (64%) | 557k | 155k | 252k | -97k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Difícil (65%) | 437k | 143k | 289k | -146k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Mortal (124%) | 1,58M | 469k | 603k | -135k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Mortal (98%) | 1,32M | 315k | 497k | -182k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro um grupo por vez: -81k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Mortal (112%) | 1,25M | 315k | 421k | -106k | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Mortal (107%) | 1,08M | 327k | 447k | -120k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14%; mais lucro um grupo por vez: -85k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (169%) | 1,03M | 317k | 614k | -297k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: -160k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (145%) | 883k | 252k | 863k | -611k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Mortal (95%) | 865k | 261k | 465k | -205k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: -91k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Mortal (102%) | 670k | 193k | 315k | -122k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500 (instâncias de 400–800)

Melhor XP segura: Energy Library (596k). Melhor lucro seguro: Energy Library (50k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (38%) | 596k | 180k | 130k | 50k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Difícil (61%) | 866k | 295k | 452k | -156k | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: -48k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Difícil (57%) | 588k | 164k | 246k | -82k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Difícil (58%) | 461k | 151k | 283k | -132k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Mortal (110%) | 1,64M | 486k | 587k | -101k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Mortal (87%) | 1,37M | 326k | 482k | -156k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro um grupo por vez: -63k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Mortal (99%) | 1,29M | 324k | 404k | -80k | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Mortal (95%) | 1,13M | 340k | 433k | -93k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14%; mais lucro um grupo por vez: -62k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (150%) | 1,07M | 329k | 599k | -270k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: -140k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (129%) | 927k | 265k | 850k | -586k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Mortal (84%) | 903k | 272k | 454k | -182k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: -74k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Mortal (91%) | 699k | 201k | 305k | -104k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550 (instâncias de 400–800)

Melhor XP segura: Energy Library (1,14M). Melhor lucro seguro: Energy Library (139k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (40%) | 1,14M | 346k | 236k | 110k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22%; mais lucro um grupo por vez: 139k/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Difícil (70%) | 1,57M | 374k | 376k | -2k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro um grupo por vez: 38k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Difícil (77%) | 1,29M | 390k | 340k | 50k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Difícil (71%) | 1,08M | 325k | 380k | -54k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 25k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Difícil (48%) | 1,05M | 357k | 349k | 8k | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 66k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Difícil (74%) | 863k | 248k | 234k | 15k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Difícil (45%) | 702k | 196k | 182k | 14k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Difícil (48%) | 570k | 187k | 217k | -31k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Mortal (93%) | 1,84M | 547k | 489k | 57k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Mortal (88%) | 1,64M | 411k | 348k | 64k | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (125%) | 1,27M | 391k | 491k | -99k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: -21k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (104%) | 1,13M | 324k | 681k | -356k | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600 (instâncias de 400–800)

Melhor XP segura: Energy Library (1,18M). Melhor lucro seguro: Energy Library (150k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (37%) | 1,18M | 357k | 225k | 132k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Seguro (39%) | 702k | 239k | 156k | 84k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Difícil (80%) | 1,69M | 424k | 336k | 88k | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Difícil (64%) | 1,61M | 384k | 363k | 21k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro um grupo por vez: 55k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Difícil (70%) | 1,32M | 399k | 326k | 73k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Difícil (64%) | 1,11M | 335k | 368k | -33k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 42k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Difícil (67%) | 889k | 256k | 224k | 32k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Difícil (41%) | 710k | 198k | 167k | 31k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Difícil (44%) | 580k | 190k | 204k | -14k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Mortal (85%) | 1,91M | 565k | 478k | 87k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (114%) | 1,30M | 400k | 474k | -74k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: -2k/h |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (94%) | 1,17M | 335k | 668k | -333k | 2,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650 (instâncias de 400–800)

Melhor XP segura: Energy Library (1,20M). Melhor lucro seguro: Energy Library (159k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (34%) | 1,20M | 364k | 211k | 152k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Seguro (40%) | 1,10M | 376k | 323k | 53k | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 100k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Seguro (38%) | 734k | 205k | 158k | 47k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Seguro (40%) | 598k | 196k | 195k | 843 | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Difícil (78%) | 1,94M | 575k | 461k | 114k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Difícil (73%) | 1,73M | 435k | 323k | 112k | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Difícil (59%) | 1,65M | 392k | 349k | 44k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro um grupo por vez: 71k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Difícil (64%) | 1,36M | 411k | 315k | 96k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Difícil (59%) | 1,15M | 345k | 357k | -11k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 59k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Difícil (62%) | 914k | 263k | 213k | 50k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (96%) | 1,39M | 396k | 771k | -375k | 3,3 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro com puxadas de até 2: -309k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (104%) | 1,34M | 412k | 464k | -51k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: 16k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700 (instâncias de 400–800)

Melhor XP segura: Energy Library (1,24M). Melhor lucro seguro: Energy Library (175k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (31%) | 1,24M | 375k | 200k | 175k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Seguro (37%) | 1,13M | 387k | 309k | 78k | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 119k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Seguro (35%) | 759k | 212k | 148k | 64k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Seguro (37%) | 612k | 201k | 182k | 18k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Difícil (72%) | 1,97M | 584k | 442k | 142k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Difícil (67%) | 1,77M | 443k | 307k | 136k | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Difícil (54%) | 1,69M | 403k | 335k | 67k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19%; mais lucro um grupo por vez: 89k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Difícil (59%) | 1,39M | 420k | 300k | 120k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Difícil (54%) | 1,18M | 356k | 344k | 12k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 77k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Difícil (57%) | 942k | 271k | 203k | 68k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (90%) | 1,48M | 422k | 795k | -374k | 3,5 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro com puxadas de até 2: -285k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (96%) | 1,36M | 420k | 445k | -25k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: 36k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750 (instâncias de 400–800)

Melhor XP segura: Energy Library (1,27M). Melhor lucro seguro: Energy Library (196k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (29%) | 1,27M | 384k | 188k | 196k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Seguro (34%) | 1,16M | 396k | 296k | 100k | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 130k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Seguro (32%) | 774k | 216k | 136k | 80k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Seguro (34%) | 632k | 207k | 174k | 33k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Difícil (67%) | 2,02M | 600k | 430k | 170k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Difícil (63%) | 1,80M | 452k | 294k | 158k | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Difícil (50%) | 1,73M | 413k | 323k | 90k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Difícil (55%) | 1,43M | 432k | 288k | 143k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Difícil (50%) | 1,21M | 365k | 332k | 33k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 94k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Difícil (53%) | 971k | 280k | 194k | 85k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Mortal (84%) | 1,51M | 431k | 777k | -346k | 3,5 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro com puxadas de até 2: -260k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (89%) | 1,40M | 431k | 434k | -3k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: 53k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800 (instâncias de 400–800)

Melhor XP segura: Falcon Bastion (1,40M). Melhor lucro seguro: Energy Library (219k).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | Seguro (40%) | 1,40M | 479k | 389k | 90k | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 143k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | Seguro (40%) | 1,37M | 383k | 358k | 25k | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro um grupo por vez: 96k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | Seguro (38%) | 1,36M | 409k | 202k | 207k | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | Seguro (40%) | 1,14M | 373k | 438k | -64k | 2,2 | Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 49k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | Difícil (62%) | 2,07M | 615k | 416k | 198k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | Difícil (58%) | 1,85M | 464k | 281k | 183k | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | Difícil (47%) | 1,77M | 423k | 310k | 113k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | Difícil (78%) | 1,55M | 443k | 762k | -319k | 3,5 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro com puxadas de até 2: -235k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | Difícil (51%) | 1,46M | 442k | 275k | 167k | 3,0 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | Difícil (47%) | 1,24M | 372k | 317k | 55k | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 112k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | Difícil (49%) | 1,00M | 289k | 185k | 104k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | Mortal (83%) | 1,43M | 441k | 419k | 22k | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: 72k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850 (instâncias de 800+)

Nenhuma instância é segura para o knight típico no 800; a menos perigosa: Mirrored Nightmare (90% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Mortal (175%) | 2,50M | 794k | 2,06M | -1,26M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -670k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Mortal (155%) | 2,34M | 715k | 1,24M | -527k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro um grupo por vez: -315k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Mortal (254%) | 2,01M | 801k | 2,65M | -1,84M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -941k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Mortal (255%) | 1,84M | 624k | 1,65M | -1,03M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Mortal (218%) | 1,83M | 487k | 2,28M | -1,80M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,04M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Mortal (165%) | 1,69M | 428k | 1,64M | -1,22M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -593k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Mortal (90%) | 1,53M | 123k | 977k | -854k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -429k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Mortal (142%) | 1,30M | 379k | 891k | -512k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Mortal (159%) | 1,19M | 329k | 2,02M | -1,69M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -944k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Mortal (152%) | 949k | 299k | 1,03M | -734k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900 (instâncias de 800+)

Nenhuma instância é segura para o knight típico no 850; a menos perigosa: Mirrored Nightmare (85% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Mortal (165%) | 2,55M | 810k | 2,04M | -1,23M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -645k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Mortal (146%) | 2,40M | 733k | 1,23M | -498k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro um grupo por vez: -294k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Mortal (210%) | 2,16M | 575k | 2,74M | -2,17M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,03M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Mortal (239%) | 2,06M | 820k | 2,63M | -1,81M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -919k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Mortal (240%) | 1,89M | 638k | 1,64M | -998k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Mortal (155%) | 1,73M | 438k | 1,63M | -1,19M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -572k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Mortal (85%) | 1,57M | 126k | 968k | -842k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -423k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Mortal (133%) | 1,33M | 387k | 879k | -492k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Mortal (149%) | 1,23M | 339k | 2,02M | -1,68M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -927k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Mortal (143%) | 974k | 307k | 1,02M | -717k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950 (instâncias de 800+)

Nenhuma instância é segura para o knight típico no 900; a menos perigosa: Mirrored Nightmare (80% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Difícil (80%) | 1,62M | 131k | 961k | -831k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -410k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Mortal (156%) | 2,66M | 844k | 2,04M | -1,19M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -621k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Mortal (137%) | 2,49M | 760k | 1,23M | -467k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro um grupo por vez: -268k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Mortal (198%) | 2,22M | 593k | 2,74M | -2,15M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,01M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Mortal (225%) | 2,14M | 852k | 2,63M | -1,78M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -891k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Mortal (227%) | 1,96M | 662k | 1,63M | -973k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Mortal (146%) | 1,78M | 451k | 1,62M | -1,17M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -558k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Mortal (126%) | 1,38M | 401k | 877k | -476k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Mortal (141%) | 1,26M | 347k | 2,01M | -1,66M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -920k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Mortal (135%) | 1,00M | 317k | 1,02M | -703k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000 (instâncias de 800+)

Nenhuma instância é segura para o knight típico no 950; a menos perigosa: Mirrored Nightmare (76% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Difícil (76%) | 1,66M | 134k | 948k | -814k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -396k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Mortal (147%) | 2,72M | 863k | 2,02M | -1,16M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -597k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Mortal (130%) | 2,55M | 779k | 1,21M | -435k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro um grupo por vez: -246k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Mortal (187%) | 2,28M | 607k | 2,72M | -2,11M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -992k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Mortal (214%) | 2,20M | 875k | 2,62M | -1,74M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -867k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Mortal (215%) | 2,00M | 678k | 1,62M | -941k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Mortal (139%) | 1,82M | 462k | 1,61M | -1,14M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -541k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Mortal (119%) | 1,41M | 411k | 867k | -456k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Mortal (134%) | 1,30M | 357k | 2,00M | -1,64M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -901k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Mortal (128%) | 1,03M | 325k | 1,01M | -683k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+ (instâncias de 800+)

Nenhuma instância é segura para o knight típico no 1000; a menos perigosa: Mirrored Nightmare (72% da sua vida na pior rodada).

| Instância | Perigo | XP crua/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | Difícil (72%) | 1,70M | 137k | 934k | -797k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -381k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | Mortal (140%) | 2,78M | 884k | 2,00M | -1,12M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -575k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | Mortal (124%) | 2,61M | 798k | 1,20M | -402k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro um grupo por vez: -223k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | Mortal (178%) | 2,35M | 626k | 2,72M | -2,09M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -974k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | Mortal (203%) | 2,26M | 897k | 2,60M | -1,70M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -851k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | Mortal (204%) | 2,05M | 694k | 1,60M | -908k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | Mortal (132%) | 1,87M | 473k | 1,59M | -1,11M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -526k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | Mortal (113%) | 1,45M | 422k | 856k | -435k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | Mortal (127%) | 1,33M | 366k | 1,98M | -1,61M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -882k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | Mortal (122%) | 1,06M | 333k | 996k | -662k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (0–150): o knight típico não consegue matar os monstros: eles recebem 15% do dano físico.
- **Burster Spectre** (150–250): o knight típico não consegue matar os monstros: eles recebem 0% do dano físico.
- **Pumin Seal** (400–800): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (400–800): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (800+): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (800+): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e as faixas de level.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, magias (valores de junho de 2026).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros.
- tibiamaps.io para os links.
