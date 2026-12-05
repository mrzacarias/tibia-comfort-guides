# Hunts instanciadas do King Aslan: druid (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um druid solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para druid e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o druid típico aguenta com segurança: 50: 210k (Cyclop Edron); 100: 299k (Cyclop Edron); 150: 765k (Stonerefiner); 200: 838k (Stonerefiner); 250: 838k (Stonerefiner); 300: 1,88M (Hero Fortress); 400: 2,31M (Hero Fortress); 500: 2,59M (Asura Mirror); 600: 3,47M (Asura Mirror); 800: 4,54M (Asura Mirror); 1000: 5,21M (Asura Mirror).
- **Perigo:** um druid tem mais ou menos um terço da vida de um knight, então muitas instâncias ficam **Difíceis** (a pior rodada tira de 40% a 80% da sua vida) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O druid testado caçou a instância de Heroes mais ou menos nos levels 215 a 227, onde ela aparece como Difícil (uns 55% no 200).
- **Presets de elemento:** os números usam um macro de **ice**. Onde os monstros de uma instância recebem bem mais earth, as Notas avisam: troque para um preset de earth lá (Forked Thorns `exevo fur tera`, Strong Terra Strike `exori gran tera`, stone shower rune). Nas hunts de Heroes testadas (Heroes recebem 90% de ice, 50% de earth) trocar o Forked Thorns pelo Strong Ice Wave deu 17% mais kills e 28% menos supplies por kill.
- **O macro que os números usam** (o macro helper do King Aslan, 5 slots de ataque):
  1. Eternal Winter (`exevo gran mas frigo`) com 6+ (a partir do level 60), primeiro.
  2. Forked Glacier (`exevo fur frigo`) com 1+ (a partir do 90), primeiro.
  3. Strong Ice Wave (`exevo gran frigo hur`) com 1+ (a partir do 40), primeiro; o druid testado tinha o upgrade da Roda do Destino.
  4. Avalanche rune com 2+, segundo (64 gold cada, contadas nos supplies).
  5. Strong Ice Strike (`exori gran frigo`) com 1+ (a partir do 80), quinto. Abaixo do 90, Ice Strike (`exori frigo`) com 1+ ocupa o slot livre.
  - Stance: Elemental Synthesis (`utito dru`): 10% do seu magic level somado a ice e earth.
  - Cura: `exura` com 90% de vida, `exura gran` com 80%, `exura vita` com 60%; great mana potion com 70% de mana, strong health potion com 50% de vida. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **Os tiros de staff dão mana desde o 15.25** (uns 32k de mana por hora com uma dream blossom staff), então os supplies de um druid ficam bem abaixo dos de um knight na mesma instância.
- **Sem imbuements nos números** (como nas hunts testadas), sem Magic Shield.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 2,6 vezes mais devagar que o druid testado (level ~220 a 227, magic level 83; o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia), então kills, XP, loot e supplies por hora são 2,6 vezes os do modelo, até onde o respawn deixa; os supplies por kill caem para 72%. A outra hunt testada confere (o modelo: 1.567 kills por hora, a hunt: 1.512).
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um druid típico: magic level 95 no 200, depois mais ou menos um level a cada 25 (100 no 300, 108 no 500, 120 no 1000), o equipamento de mago das estimativas públicas com spellbook, a vida da Roda do Destino, uma dream blossom staff a partir do 80 e nenhum imbuement (como nas hunts testadas). O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); o Forked Glacier, novo demais para o Canary, usa o base power do TibiaWiki do mesmo jeito; a força do Strong Ice Wave com o upgrade da Roda foi ajustada nas duas hunts testadas. Magias de área acertam a puxada toda; o Forked Glacier pula para 7 monstros.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é a pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90, com cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), como parte da sua vida (meio box encostado numa parede: melee inteiro de no máximo 5 monstros). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O druid típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level ~215 a 220, magic level 83, 12,8 minutos, dezembro de 2026, com Forked Thorns (earth) no macro: 323 kills (Hero 136, Vicious Squire 112, Renegade Knight 45, Vile Grandmaster 27, Lich 3) = 1.512 por hora, **1,69M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 206k de supplies (137 por kill) e 401k de cura por hora; o loot valeu uns 580k por hora em preço de NPC (sem pegar grapes nem great health potions). Meio box, sem imbuements, Elemental Synthesis.
- **Hero Fortress de novo**, o mesmo druid logo depois, level ~220 a 227, 10,8 minutos, com Strong Ice Wave (e o upgrade da Roda) no lugar do Forked Thorns: 320 kills (Hero 134, Vicious Squire 109, Renegade Knight 47, Vile Grandmaster 27, Lich 3) = 1.770 por hora, **1,98M de Raw XP por hora**, 174k de supplies (98 por kill) e 432k de cura por hora; loot de uns 614k por hora em preço de NPC. O modelo antes da calibração, no 222: 691 kills por hora e 136 gold de supplies por kill. Esta hunt define o ritmo e os supplies; a primeira confere.
- Para comparar, na mesma instância: um sorcerer level 214 a 225 fez uns 1,9M de Raw XP por hora com 82k de supplies, um knight level 235 1,70M (1,96M com Blood Rage) (os outros guias).

## Levels 50–100

Melhor XP segura: Cyclop Edron (210k). Melhor lucro seguro: Cyclop Edron (1k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (40%) | 210k | 64k | 62k | 1k | 1,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (787%) | 1,86M | 1,15M | 661k | 491k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (163%) | 958k | 505k | 226k | 279k | 3,1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (332%) | 702k | 371k | 440k | -69k | 1,1 | Gazer Spectre 100% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Mortal (97%) | 540k | 388k | 64k | 324k | 3,5 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (100%) | 517k | 265k | 91k | 174k | 2,6 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Mortal (82%) | 215k | 0 | 45k | -45k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |

## Levels 100–150

Melhor XP segura: Cyclop Edron (299k). Melhor lucro seguro: Cyclop Edron (66k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (40%) | 299k | 91k | 25k | 66k | 3,1 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (66%) | 642k | 329k | 53k | 277k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (51%) | 615k | 442k | 77k | 365k | 3,3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (48%) | 233k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (460%) | 2,64M | 1,64M | 390k | 1,25M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (102%) | 1,40M | 735k | 176k | 560k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (195%) | 1,36M | 718k | 398k | 319k | 1,1 | Gazer Spectre 100% |

## Levels 150–200

Melhor XP segura: Stonerefiner (765k). Melhor lucro seguro: Stonerefiner (502k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (36%) | 765k | 550k | 54k | 495k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (31%) | 343k | 105k | 34k | 70k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (34%) | 266k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (72%) | 1,61M | 851k | 153k | 697k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (47%) | 709k | 363k | 55k | 308k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (280%) | 2,61M | 1,41M | 443k | 968k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (191%) | 2,29M | 1,71M | 277k | 1,43M | 3,1 | Werelion 51%, Werelioness 49% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Mortal (82%) | 1,16M | 567k | 166k | 401k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (356%) | 808k | 244k | 899k | -655k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

## Levels 200–250

Melhor XP segura: Stonerefiner (838k). Melhor lucro seguro: Stonerefiner (546k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (26%) | 838k | 602k | 63k | 539k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (39%) | 824k | 422k | 64k | 358k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | 404k | 123k | 26k | 97k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (26%) | 299k | 0 | 0 | 0 | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (55%) | 1,82M | 962k | 146k | 816k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (57%) | 1,25M | 608k | 136k | 472k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (211%) | 3,00M | 1,62M | 407k | 1,21M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (147%) | 2,62M | 1,96M | 258k | 1,70M | 3,1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (275%) | 948k | 286k | 735k | -449k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

## Levels 250–300

Melhor XP segura: Stonerefiner (838k). Melhor lucro seguro: Stonerefiner (547k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (21%) | 838k | 602k | 62k | 540k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (32%) | 832k | 426k | 60k | 366k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (19%) | 408k | 124k | 21k | 103k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (77%) | 2,25M | 951k | 255k | 696k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (51%) | 2,08M | 1,09M | 152k | 943k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (55%) | 1,80M | 1,40M | 168k | 1,24M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (46%) | 1,27M | 620k | 129k | 491k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (372%) | 5,20M | 2,08M | 1,17M | 905k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (183%) | 3,75M | 2,28M | 403k | 1,88M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (228%) | 3,68M | 1,86M | 543k | 1,32M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (190%) | 3,34M | 1,65M | 537k | 1,12M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (141%) | 3,15M | 1,56M | 376k | 1,19M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (108%) | 2,45M | 1,59M | 354k | 1,24M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (123%) | 2,17M | 731k | 375k | 355k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (223%) | 1,99M | 893k | 382k | 511k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (133%) | 1,69M | 811k | 385k | 427k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (129%) | 1,58M | 1,01M | 314k | 694k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (179%) | 1,40M | 646k | 321k | 325k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (128%) | 1,07M | 637k | 455k | 182k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |

## Levels 300–350

Melhor XP segura: Hero Fortress (1,88M). Melhor lucro seguro: Iksupan (969k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (38%) | 1,88M | 992k | 135k | 857k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (39%) | 1,46M | 1,13M | 166k | 969k | 1,4 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (39%) | 1,32M | 644k | 127k | 517k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (27%) | 843k | 432k | 58k | 374k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (18%) | 838k | 602k | 62k | 540k | 3,3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (65%) | 2,31M | 975k | 250k | 724k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (73%) | 1,98M | 1,05M | 327k | 720k | 1,1 | Gazer Spectre 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (314%) | 5,30M | 2,12M | 1,11M | 1,01M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (155%) | 3,83M | 2,33M | 390k | 1,94M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (192%) | 3,69M | 1,86M | 503k | 1,36M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (160%) | 3,45M | 1,71M | 522k | 1,19M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (119%) | 3,18M | 1,58M | 364k | 1,21M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (91%) | 2,56M | 1,66M | 344k | 1,32M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (103%) | 2,21M | 746k | 368k | 378k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (188%) | 2,06M | 922k | 374k | 548k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (112%) | 1,74M | 833k | 377k | 455k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (109%) | 1,61M | 1,03M | 305k | 721k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (151%) | 1,46M | 673k | 316k | 357k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (108%) | 1,10M | 656k | 443k | 213k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |

## Levels 350–400

Melhor XP segura: Hero Fortress (2,25M). Melhor lucro seguro: Iksupan (1,41M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (37%) | 2,25M | 1,19M | 155k | 1,03M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (40%) | 2,03M | 1,58M | 169k | 1,41M | 2,1 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (33%) | 1,41M | 689k | 134k | 555k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (24%) | 935k | 479k | 69k | 410k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (16%) | 925k | 665k | 74k | 591k | 3,3 | Stonerefiner 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (79%) | 2,71M | 1,76M | 350k | 1,41M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (56%) | 2,42M | 1,02M | 256k | 768k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (64%) | 2,04M | 1,08M | 328k | 749k | 1,1 | Gazer Spectre 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (272%) | 5,54M | 2,21M | 1,09M | 1,12M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (134%) | 4,02M | 2,45M | 389k | 2,06M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (166%) | 3,86M | 1,95M | 502k | 1,45M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (139%) | 3,63M | 1,80M | 520k | 1,28M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (103%) | 3,44M | 1,71M | 369k | 1,34M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (89%) | 2,32M | 782k | 367k | 415k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (163%) | 2,13M | 954k | 371k | 583k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (141%) | 1,97M | 906k | 361k | 545k | 2,4 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (97%) | 1,77M | 847k | 373k | 474k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (94%) | 1,75M | 1,12M | 352k | 768k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 2: 798k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (93%) | 1,15M | 690k | 440k | 250k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |

## Levels 400–450

Melhor XP segura: Hero Fortress (2,31M). Melhor lucro seguro: Iksupan (1,41M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (33%) | 2,31M | 1,22M | 152k | 1,06M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (59%) | 3,23M | 1,36M | 274k | 1,09M | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (77%) | 3,09M | 2,31M | 239k | 2,07M | 3,1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (69%) | 2,75M | 1,79M | 341k | 1,45M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (79%) | 2,37M | 800k | 361k | 439k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (79%) | 1,68M | 1,01M | 357k | 656k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (122%) | 4,28M | 2,04M | 417k | 1,62M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (119%) | 3,92M | 1,97M | 370k | 1,60M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (160%) | 3,39M | 2,09M | 477k | 1,61M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (115%) | 3,02M | 1,82M | 455k | 1,37M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (199%) | 2,82M | 1,61M | 981k | 633k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (173%) | 2,74M | 1,63M | 409k | 1,22M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (128%) | 2,44M | 1,40M | 410k | 994k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (98%) | 1,97M | 1,34M | 359k | 985k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (120%) | 1,88M | 1,05M | 370k | 679k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (116%) | 1,60M | 1,05M | 380k | 671k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (110%) | 220k | 133k | 508k | -375k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Hero Fortress (2,34M). Melhor lucro seguro: Iksupan (1,65M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (29%) | 2,34M | 1,24M | 144k | 1,09M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (53%) | 3,36M | 1,42M | 268k | 1,15M | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (69%) | 3,09M | 2,31M | 232k | 2,08M | 3,1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (62%) | 2,86M | 1,86M | 331k | 1,53M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (71%) | 2,46M | 830k | 356k | 474k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (71%) | 1,72M | 1,04M | 352k | 684k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (109%) | 4,36M | 2,08M | 408k | 1,67M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (106%) | 4,04M | 2,03M | 362k | 1,67M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (143%) | 3,45M | 2,12M | 461k | 1,66M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (103%) | 3,12M | 1,89M | 446k | 1,44M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (178%) | 2,91M | 1,67M | 932k | 733k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (154%) | 2,79M | 1,65M | 398k | 1,26M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (115%) | 2,51M | 1,44M | 403k | 1,04M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (88%) | 2,06M | 1,41M | 357k | 1,05M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (108%) | 1,91M | 1,07M | 362k | 706k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (104%) | 1,61M | 1,06M | 369k | 687k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (99%) | 220k | 133k | 501k | -368k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Asura Mirror (2,59M). Melhor lucro seguro: Iksupan (1,65M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 2,59M | 1,09M | 241k | 854k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (62%) | 3,09M | 2,31M | 226k | 2,08M | 3,1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (79%) | 3,01M | 1,44M | 434k | 1,01M | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (56%) | 2,89M | 1,88M | 324k | 1,56M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (64%) | 2,52M | 850k | 351k | 499k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (79%) | 2,08M | 1,42M | 348k | 1,07M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (64%) | 1,77M | 1,07M | 348k | 723k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (98%) | 4,51M | 2,15M | 399k | 1,75M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (96%) | 4,12M | 2,07M | 353k | 1,72M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (130%) | 3,58M | 2,20M | 453k | 1,75M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (93%) | 3,20M | 1,94M | 436k | 1,50M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (161%) | 3,02M | 1,73M | 887k | 839k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (139%) | 2,84M | 1,68M | 388k | 1,29M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (104%) | 2,59M | 1,49M | 397k | 1,10M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (97%) | 1,99M | 1,11M | 358k | 751k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (94%) | 1,68M | 1,10M | 365k | 736k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (89%) | 220k | 133k | 494k | -361k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Asura Mirror (2,67M). Melhor lucro seguro: Iksupan (1,67M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 2,67M | 1,13M | 238k | 891k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (75%) | 4,40M | 2,18M | 344k | 1,84M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (72%) | 3,10M | 1,49M | 427k | 1,06M | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (57%) | 3,09M | 2,31M | 221k | 2,09M | 3,1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (51%) | 2,96M | 1,93M | 320k | 1,61M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (72%) | 2,18M | 1,49M | 346k | 1,14M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (58%) | 1,85M | 1,12M | 346k | 770k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (90%) | 4,59M | 2,19M | 392k | 1,80M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (88%) | 4,23M | 2,12M | 345k | 1,78M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (118%) | 3,64M | 2,24M | 438k | 1,80M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (85%) | 3,28M | 1,98M | 427k | 1,56M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (147%) | 3,10M | 1,77M | 831k | 939k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (127%) | 2,90M | 1,72M | 379k | 1,34M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (95%) | 2,64M | 1,52M | 390k | 1,13M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (89%) | 2,00M | 1,12M | 350k | 766k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (86%) | 1,71M | 1,12M | 358k | 761k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (81%) | 220k | 133k | 488k | -355k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Asura Mirror (3,47M). Melhor lucro seguro: Iksupan (1,67M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 3,47M | 1,47M | 255k | 1,21M | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (69%) | 4,50M | 2,24M | 338k | 1,90M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (75%) | 3,80M | 2,05M | 339k | 1,71M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (78%) | 3,35M | 2,02M | 420k | 1,60M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (66%) | 3,17M | 1,52M | 421k | 1,10M | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (52%) | 3,09M | 2,31M | 218k | 2,09M | 3,1 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (66%) | 2,19M | 1,50M | 340k | 1,16M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (54%) | 1,85M | 1,12M | 341k | 777k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (79%) | 1,75M | 1,14M | 354k | 790k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (75%) | 220k | 133k | 484k | -351k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (82%) | 4,70M | 2,24M | 386k | 1,86M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (81%) | 4,28M | 2,15M | 339k | 1,81M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (109%) | 3,76M | 2,31M | 435k | 1,88M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (145%) | 3,75M | 2,14M | 1,06M | 1,09M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (92%) | 3,22M | 1,80M | 445k | 1,35M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (117%) | 2,94M | 1,74M | 373k | 1,37M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (87%) | 2,68M | 1,55M | 384k | 1,16M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Asura Mirror (3,95M). Melhor lucro seguro: Iksupan (1,67M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 3,95M | 1,67M | 246k | 1,42M | 2,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (76%) | 4,77M | 2,27M | 380k | 1,89M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (64%) | 4,50M | 2,24M | 331k | 1,91M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (75%) | 4,35M | 2,18M | 334k | 1,85M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (77%) | 4,13M | 2,05M | 452k | 1,59M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (70%) | 3,81M | 2,06M | 332k | 1,73M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (72%) | 3,43M | 2,07M | 415k | 1,66M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (61%) | 3,23M | 1,55M | 415k | 1,13M | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (71%) | 3,22M | 2,19M | 407k | 1,79M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (60%) | 2,85M | 1,72M | 379k | 1,34M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (73%) | 1,79M | 1,17M | 351k | 820k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (69%) | 220k | 133k | 480k | -347k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (134%) | 3,84M | 2,20M | 1,02M | 1,17M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (101%) | 3,80M | 2,34M | 425k | 1,91M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (85%) | 3,29M | 1,84M | 439k | 1,40M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (108%) | 2,98M | 1,77M | 366k | 1,40M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (81%) | 2,74M | 1,58M | 380k | 1,20M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Asura Mirror (4,05M). Melhor lucro seguro: Iksupan (1,67M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 4,05M | 1,71M | 239k | 1,47M | 2,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (75%) | 5,35M | 3,26M | 350k | 2,91M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (80%) | 4,94M | 2,48M | 344k | 2,14M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (71%) | 4,89M | 2,33M | 375k | 1,96M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (59%) | 4,55M | 2,26M | 322k | 1,94M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (71%) | 4,20M | 2,08M | 442k | 1,64M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (65%) | 3,86M | 2,08M | 325k | 1,76M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (67%) | 3,49M | 2,11M | 405k | 1,70M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (79%) | 3,34M | 1,86M | 429k | 1,43M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (66%) | 3,31M | 2,26M | 401k | 1,86M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (56%) | 2,93M | 1,77M | 375k | 1,40M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (75%) | 2,79M | 1,60M | 373k | 1,23M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (68%) | 1,82M | 1,19M | 344k | 845k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (64%) | 220k | 133k | 474k | -342k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (125%) | 3,95M | 2,25M | 971k | 1,28M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (94%) | 3,85M | 2,37M | 413k | 1,96M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (101%) | 3,02M | 1,79M | 359k | 1,43M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Asura Mirror (4,15M). Melhor lucro seguro: Roshamuul (1,75M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (73%) | 5,67M | 3,45M | 401k | 3,05M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (77%) | 5,12M | 3,17M | 245k | 2,92M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (75%) | 5,04M | 2,53M | 338k | 2,19M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (66%) | 4,97M | 2,37M | 369k | 2,00M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (55%) | 4,65M | 2,31M | 316k | 1,99M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (80%) | 4,57M | 2,31M | 412k | 1,90M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (67%) | 4,31M | 2,13M | 436k | 1,70M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (63%) | 3,57M | 2,16M | 400k | 1,76M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (74%) | 3,41M | 1,91M | 425k | 1,48M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (62%) | 3,34M | 2,28M | 395k | 1,88M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (52%) | 3,00M | 1,81M | 372k | 1,44M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (70%) | 2,84M | 1,64M | 370k | 1,27M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (63%) | 1,82M | 1,19M | 339k | 855k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (60%) | 220k | 133k | 471k | -338k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (117%) | 4,03M | 2,30M | 930k | 1,37M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (88%) | 3,97M | 2,44M | 410k | 2,03M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (94%) | 3,05M | 1,81M | 352k | 1,46M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Asura Mirror (4,54M). Melhor lucro seguro: Were Lions (2,39M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (69%) | 5,75M | 3,50M | 394k | 3,11M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (72%) | 5,62M | 2,68M | 366k | 2,31M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (72%) | 5,12M | 3,17M | 240k | 2,93M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (70%) | 5,10M | 2,56M | 332k | 2,23M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (52%) | 4,66M | 2,31M | 311k | 2,00M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (244%) | 6,54M | 4,15M | 2,55M | 1,60M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (199%) | 5,90M | 3,61M | 1,50M | 2,10M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (279%) | 5,43M | 4,32M | 3,48M | 839k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 878k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (242%) | 4,29M | 2,36M | 3,22M | -859k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -262k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (259%) | 3,92M | 2,65M | 2,74M | -93k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 40k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (206%) | 3,78M | 2,20M | 1,24M | 962k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (208%) | 2,53M | 1,28M | 2,55M | -1,26M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -428k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (120%) | 2,16M | 349k | 508k | -159k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (222%) | 2,13M | 1,34M | 1,52M | -177k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (265%) | 1,69M | 899k | 1,89M | -990k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Asura Mirror (4,57M). Melhor lucro seguro: Were Lions (2,43M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (65%) | 5,80M | 3,53M | 386k | 3,14M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (68%) | 5,67M | 2,70M | 361k | 2,34M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (68%) | 5,59M | 2,80M | 336k | 2,47M | 4,3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (67%) | 5,32M | 2,63M | 493k | 2,14M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (68%) | 5,12M | 3,17M | 236k | 2,93M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (230%) | 6,66M | 4,23M | 2,51M | 1,71M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (187%) | 6,02M | 3,68M | 1,47M | 2,21M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (263%) | 5,53M | 4,40M | 3,44M | 963k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 993k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (228%) | 4,37M | 2,41M | 3,18M | -774k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -201k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (244%) | 3,99M | 2,70M | 2,70M | -5k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 118k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (194%) | 3,83M | 2,23M | 1,20M | 1,03M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (123%) | 3,39M | 548k | 804k | -256k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -147k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (196%) | 2,59M | 1,31M | 2,52M | -1,21M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -386k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (210%) | 2,17M | 1,37M | 1,49M | -119k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (250%) | 1,71M | 912k | 1,85M | -934k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Asura Mirror (5,04M). Melhor lucro seguro: Were Lions (2,61M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (61%) | 6,10M | 3,71M | 397k | 3,31M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (64%) | 5,92M | 2,82M | 367k | 2,45M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (64%) | 5,82M | 2,92M | 343k | 2,58M | 4,3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (52%) | 5,64M | 2,80M | 374k | 2,43M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (63%) | 5,54M | 2,74M | 502k | 2,24M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (218%) | 6,85M | 4,35M | 2,52M | 1,83M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (177%) | 6,20M | 3,79M | 1,47M | 2,32M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (248%) | 5,69M | 4,53M | 3,44M | 1,08M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 1,10M/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (216%) | 4,48M | 2,47M | 3,17M | -701k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -146k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (231%) | 4,09M | 2,77M | 2,69M | 72k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 189k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (183%) | 3,96M | 2,31M | 1,20M | 1,10M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (116%) | 3,48M | 561k | 782k | -222k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -137k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (186%) | 2,64M | 1,34M | 2,49M | -1,15M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -346k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (198%) | 2,22M | 1,40M | 1,47M | -68k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (237%) | 1,75M | 932k | 1,83M | -894k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Asura Mirror (5,14M). Melhor lucro seguro: Were Lions (2,61M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (62%) | 6,23M | 3,13M | 385k | 2,74M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (58%) | 6,16M | 3,75M | 390k | 3,36M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (61%) | 6,08M | 2,90M | 363k | 2,53M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (60%) | 5,58M | 2,76M | 494k | 2,27M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (61%) | 5,43M | 3,36M | 245k | 3,11M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (207%) | 6,98M | 4,43M | 2,49M | 1,94M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (168%) | 6,31M | 3,86M | 1,43M | 2,42M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (236%) | 5,80M | 4,61M | 3,41M | 1,21M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (205%) | 4,57M | 2,51M | 3,13M | -619k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -92k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (219%) | 4,16M | 2,82M | 2,66M | 159k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 266k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (174%) | 3,99M | 2,33M | 1,16M | 1,17M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (110%) | 3,54M | 571k | 745k | -174k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -126k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (176%) | 2,69M | 1,37M | 2,45M | -1,09M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -299k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (188%) | 2,25M | 1,42M | 1,43M | -9k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (224%) | 1,78M | 951k | 1,80M | -849k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Asura Mirror (5,21M). Melhor lucro seguro: Were Lions (2,61M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (59%) | 6,35M | 3,19M | 379k | 2,81M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (55%) | 6,27M | 3,82M | 385k | 3,43M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (58%) | 6,13M | 2,92M | 357k | 2,56M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (57%) | 5,65M | 2,80M | 487k | 2,31M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (58%) | 5,43M | 3,36M | 241k | 3,12M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (197%) | 7,09M | 4,50M | 2,45M | 2,05M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (160%) | 6,43M | 3,93M | 1,40M | 2,53M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (224%) | 5,89M | 4,68M | 3,35M | 1,33M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (176%) | 5,75M | 3,35M | 1,86M | 1,49M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (195%) | 4,67M | 2,57M | 3,11M | -539k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -33k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (208%) | 4,23M | 2,86M | 2,61M | 247k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 346k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (105%) | 3,60M | 581k | 710k | -129k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (168%) | 2,75M | 1,39M | 2,42M | -1,03M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -253k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (179%) | 2,30M | 1,45M | 1,40M | 47k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (214%) | 1,81M | 965k | 1,76M | -797k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, magias e as mudanças de vocação do 15.25 (Forked Glacier, Forked Thorns, stances, staffs).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros, fórmulas de dano das magias.
- tibiamaps.io para os links.
