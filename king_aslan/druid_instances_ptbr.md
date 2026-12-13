# Hunts instanciadas do King Aslan: druid (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um druid solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para druid e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o druid típico aguenta com segurança: 50: 268k (Cyclop Edron); 100: 1,70M (Ravenous Lava Lurker); 150: 1,90M (Hero Fortress); 200: 2,14M (Hero Fortress); 250: 2,17M (Hero Fortress); 300: 2,20M (Hero Fortress); 400: 3,22M (Gazer Spectre); 500: 3,73M (Summer Court); 600: 5,17M (Summer Court); 800: 6,03M (Nimmersatt's Dragons); 1000: 6,89M (Cobra Bastion).
- **Perigo:** um druid tem mais ou menos um terço da vida de um knight, mas o `exura vita` cura quase tudo a cada segundo, e o Perigo conta isso. Instâncias que batem forte demais ficam **Difíceis** (a sua vida cai de 40% a 80% na pior rodada, com a cura contada) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O druid testado caçou a instância de Heroes mais ou menos nos levels 215 a 227, onde ela aparece como Segura (uns 28% no 200).
- **Presets de elemento:** os números usam um macro de **ice**. Onde os monstros de uma instância recebem bem mais earth, as Notas avisam: troque para um preset de earth lá (Forked Thorns `exevo fur tera`, Strong Terra Strike `exori gran tera`, stone shower rune). Nas hunts de Heroes testadas (Heroes recebem 90% de ice, 50% de earth) trocar o Forked Thorns pelo Strong Ice Wave deu 17% mais kills e 28% menos supplies por kill.
- **Posicionamento:** os números contam no máximo 4 monstros colados em você (um meio box encostado numa parede tem 5, um box de canto 3). Kitar (andar com a puxada atrás de você) leva menos dano que qualquer box: use onde uma instância aparece como Difícil.
- **O macro que os números usam** (o macro helper do King Aslan, 5 slots de ataque):
  1. Eternal Winter (`exevo gran mas frigo`) com 6+ (a partir do level 60), primeiro.
  2. Forked Glacier (`exevo fur frigo`) com 1+ (a partir do 90), primeiro.
  3. Strong Ice Wave (`exevo gran frigo hur`) com 1+ (a partir do 40), primeiro; o druid testado tinha o upgrade da Roda do Destino.
  4. Avalanche rune com 2+, segundo (64 gold cada, contadas nos supplies).
  5. Strong Ice Strike (`exori gran frigo`) com 1+ (a partir do 80), quinto. Abaixo do 90, Ice Strike (`exori frigo`) com 1+ ocupa o slot livre.
  - Stance: Elemental Synthesis (`utito dru`): 10% do seu magic level somado a ice e earth.
  - Cura: `exura` com 90% de vida, `exura gran` com 80%, `exura vita` com 60%; great mana potion com 70% de mana, strong health potion com 50% de vida. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **Os tiros de staff dão mana desde o 15.25** (uns 32k de mana por hora com uma dream blossom staff), então os supplies de um druid ficam bem abaixo dos de um knight na mesma instância.
- **Sem imbuements nos números** (como nas hunts testadas), sem Magic Shield. Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 2,55 vezes mais devagar que o druid testado no level ~220 a 227 (magic level 83) e 2,8 vezes mais devagar no 300 (magic level 92), com o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia. O guia usa a média das duas, 2,67: kills, XP, loot e supplies por hora são 2,67 vezes os do modelo, até onde o respawn deixa; os supplies por kill caem para 82%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um druid típico: magic level 95 no 200, depois mais ou menos um level a cada 25 (100 no 300, 108 no 500, 120 no 1000), o equipamento de mago das estimativas públicas com spellbook, a vida da Roda do Destino, uma dream blossom staff a partir do 80 e nenhum imbuement (como nas hunts testadas). O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); o Forked Glacier, novo demais para o Canary, usa o base power do TibiaWiki do mesmo jeito; a força do Strong Ice Wave com o upgrade da Roda foi ajustada nas duas hunts testadas. Magias de área acertam a puxada toda; o Forked Glacier pula para 7 monstros.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90: cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura vita`) uma vez por segundo; as potions não entram, então são margem extra. Onde um terço ou mais dos monstros te paralisam (asuras, furies e outros), o Perigo usa a pior puxada, mais um monstro chegando e nenhuma cura no meio: paralisado, você não consegue recuar nem sair dos beams. É uma parte da sua vida (no máximo 4 monstros colados em você: um meio box encostado numa parede tem 5, um box de canto 3). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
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
- **Hero Fortress de novo**, o mesmo druid logo depois, level ~220 a 227, 10,8 minutos, com Strong Ice Wave (e o upgrade da Roda) no lugar do Forked Thorns: 320 kills (Hero 134, Vicious Squire 109, Renegade Knight 47, Vile Grandmaster 27, Lich 3) = 1.770 por hora, **1,98M de Raw XP por hora**, 174k de supplies (98 por kill) e 432k de cura por hora; loot de uns 614k por hora em preço de NPC. O modelo antes da calibração, no 222: 694 kills por hora e 131 gold de supplies por kill. Esta hunt define o ponto do level 220 do ritmo e os supplies; a primeira confere.
- **Hero Fortress no level 300** (magic level 92), 9 de dezembro, 12,9 minutos, o macro acima: 443 kills (Hero 183, Vicious Squire 158, Renegade Knight 62, Vile Grandmaster 36, Lich 4) = 2.068 por hora, **2,31M de Raw XP por hora**, 204k de supplies (98 por kill) e 425k de cura por hora; loot de uns 800k por hora em preço de NPC. O modelo antes da calibração, no 300: 738 kills por hora e 111 gold de supplies por kill. Esta hunt define o ponto do level 300.
- Para comparar, na mesma instância: um sorcerer level 214 a 225 fez uns 1,9M de Raw XP por hora com 82k de supplies, um knight level 235 1,70M (1,96M com Blood Rage) (os outros guias).

## Levels 50–100

Melhor XP segura: Cyclop Edron (268k). Melhor lucro seguro: Cyclop Edron (30k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (37%) | 268k | 82k | 52k | 30k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (45%) | 563k | 405k | 75k | 330k | 3,5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (41%) | 224k | 0 | 53k | -53k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (639%) | 1,94M | 1,20M | 744k | 458k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (85%) | 1,09M | 573k | 272k | 301k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (213%) | 733k | 387k | 523k | -136k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (137%) | 572k | 293k | 92k | 201k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,70M). Melhor lucro seguro: Stonerefiner (384k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (38%) | 1,70M | 0 | 367k | -367k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (23%) | 642k | 461k | 90k | 371k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (20%) | 314k | 96k | 47k | 49k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (52%) | 1,64M | 867k | 220k | 647k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (331%) | 2,76M | 1,71M | 449k | 1,26M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (103%) | 1,42M | 749k | 473k | 275k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (88%) | 683k | 350k | 77k | 273k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,90M). Melhor lucro seguro: Hero Fortress (809k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (37%) | 1,90M | 1,00M | 192k | 809k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (39%) | 1,21M | 590k | 196k | 394k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8%; mais lucro com puxadas de até 2: 415k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (17%) | 798k | 573k | 64k | 509k | 3,3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (27%) | 684k | 0 | 113k | -113k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (69%) | 1,68M | 889k | 425k | 464k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (62%) | 759k | 389k | 77k | 312k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (182%) | 2,73M | 1,47M | 523k | 948k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (95%) | 2,38M | 1,78M | 326k | 1,46M | 3,1 | Werelion 51%, Werelioness 49% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (258%) | 843k | 254k | 1,07M | -814k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

## Levels 200–250

Melhor XP segura: Hero Fortress (2,14M). Melhor lucro seguro: Hero Fortress (950k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (28%) | 2,14M | 1,13M | 180k | 950k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (27%) | 1,29M | 631k | 160k | 471k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (12%) | 873k | 627k | 74k | 553k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (11%) | 421k | 128k | 31k | 98k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (74%) | 2,73M | 2,04M | 304k | 1,74M | 3,1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (53%) | 1,88M | 994k | 402k | 592k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (46%) | 860k | 440k | 75k | 365k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (126%) | 3,12M | 1,69M | 481k | 1,20M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (190%) | 989k | 298k | 873k | -575k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

## Levels 250–300

Melhor XP segura: Hero Fortress (2,17M). Melhor lucro seguro: Iksupan (1,44M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (23%) | 2,17M | 1,14M | 176k | 966k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | 2,11M | 1,64M | 213k | 1,43M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (22%) | 1,32M | 642k | 151k | 491k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | 873k | 627k | 74k | 554k | 3,3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (71%) | 3,28M | 1,63M | 442k | 1,19M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 2,73M | 2,04M | 292k | 1,75M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (61%) | 2,26M | 762k | 446k | 316k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (43%) | 1,88M | 994k | 390k | 604k | 1,1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (66%) | 1,76M | 846k | 457k | 389k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (64%) | 1,11M | 664k | 540k | 124k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (300%) | 5,42M | 2,17M | 1,39M | 774k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (102%) | 3,91M | 2,38M | 462k | 1,92M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (155%) | 3,84M | 1,94M | 632k | 1,31M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (111%) | 3,48M | 1,72M | 612k | 1,11M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (103%) | 2,44M | 1,01M | 297k | 718k | 1,8 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (145%) | 2,08M | 932k | 447k | 484k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (161%) | 1,65M | 1,05M | 373k | 678k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (122%) | 1,61M | 1,05M | 347k | 699k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (106%) | 1,46M | 674k | 379k | 295k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Melhor XP segura: Hero Fortress (2,20M). Melhor lucro seguro: Iksupan (1,51M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (19%) | 2,20M | 1,16M | 169k | 992k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (29%) | 2,19M | 1,70M | 203k | 1,50M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (37%) | 2,07M | 1,09M | 389k | 704k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (18%) | 1,37M | 666k | 148k | 517k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (32%) | 879k | 450k | 67k | 383k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (70%) | 3,90M | 1,94M | 441k | 1,49M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (66%) | 2,79M | 1,34M | 550k | 789k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (51%) | 2,77M | 2,07M | 285k | 1,79M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (52%) | 2,31M | 778k | 438k | 341k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (54%) | 1,14M | 684k | 527k | 157k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (252%) | 5,53M | 2,21M | 1,32M | 893k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (84%) | 3,99M | 2,43M | 447k | 1,98M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (130%) | 3,85M | 1,94M | 594k | 1,35M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (92%) | 3,60M | 1,78M | 596k | 1,19M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (96%) | 3,20M | 1,33M | 325k | 1,01M | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (121%) | 2,15M | 962k | 438k | 524k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (136%) | 1,67M | 1,07M | 362k | 708k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (103%) | 1,65M | 1,07M | 337k | 735k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (88%) | 1,53M | 702k | 374k | 328k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Melhor XP segura: Iksupan (2,39M). Melhor lucro seguro: Iksupan (1,66M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (25%) | 2,39M | 1,86M | 214k | 1,65M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (17%) | 2,35M | 1,24M | 180k | 1,06M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (32%) | 2,13M | 1,12M | 389k | 734k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | 1,45M | 708k | 156k | 552k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (71%) | 4,19M | 2,55M | 446k | 2,11M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (59%) | 4,18M | 2,07M | 448k | 1,63M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (78%) | 3,79M | 1,88M | 594k | 1,28M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (70%) | 3,47M | 1,87M | 452k | 1,42M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (44%) | 3,03M | 2,27M | 294k | 1,98M | 3,1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (55%) | 2,90M | 1,39M | 548k | 844k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (45%) | 2,42M | 816k | 436k | 380k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (75%) | 1,60M | 735k | 372k | 363k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (47%) | 1,20M | 719k | 523k | 197k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (216%) | 5,78M | 2,31M | 1,30M | 1,01M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (111%) | 4,03M | 2,04M | 593k | 1,44M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (86%) | 3,89M | 1,62M | 337k | 1,28M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (103%) | 2,22M | 995k | 434k | 561k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (118%) | 1,83M | 1,17M | 418k | 750k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 2: 786k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (89%) | 1,77M | 1,15M | 344k | 806k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Melhor XP segura: Gazer Spectre (3,22M). Melhor lucro seguro: Were Lions (2,13M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 1,75M | 1,06M | 424k | 633k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (71%) | 4,47M | 2,13M | 493k | 1,63M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (62%) | 4,37M | 2,66M | 439k | 2,22M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (51%) | 4,32M | 2,14M | 437k | 1,71M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (69%) | 4,09M | 2,05M | 433k | 1,62M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (76%) | 4,03M | 1,68M | 327k | 1,35M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (67%) | 3,84M | 1,90M | 576k | 1,33M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (61%) | 3,52M | 1,90M | 438k | 1,46M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (78%) | 2,54M | 1,46M | 485k | 979k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (49%) | 2,05M | 1,40M | 426k | 975k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (70%) | 1,96M | 1,09M | 440k | 654k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (66%) | 1,67M | 1,10M | 449k | 647k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (60%) | 230k | 139k | 603k | -465k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (110%) | 3,54M | 2,18M | 559k | 1,62M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (151%) | 3,15M | 1,90M | 534k | 1,37M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (145%) | 2,95M | 1,68M | 1,11M | 573k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 600k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (122%) | 2,86M | 1,70M | 479k | 1,22M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Gazer Spectre (3,22M). Melhor lucro seguro: Were Lions (2,14M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 1,79M | 1,08M | 418k | 663k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (72%) | 4,77M | 2,95M | 342k | 2,61M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (62%) | 4,55M | 2,17M | 482k | 1,69M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (54%) | 4,48M | 2,72M | 427k | 2,30M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (45%) | 4,33M | 2,15M | 423k | 1,73M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (60%) | 4,22M | 2,12M | 424k | 1,69M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (68%) | 4,12M | 1,72M | 319k | 1,40M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (59%) | 3,97M | 1,97M | 564k | 1,40M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (69%) | 2,62M | 1,51M | 477k | 1,03M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (44%) | 2,15M | 1,47M | 424k | 1,05M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (61%) | 2,00M | 1,11M | 430k | 684k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (58%) | 1,68M | 1,10M | 436k | 665k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (52%) | 230k | 139k | 595k | -457k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (97%) | 3,60M | 2,21M | 540k | 1,67M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (135%) | 3,25M | 1,97M | 523k | 1,44M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (128%) | 3,04M | 1,74M | 1,05M | 685k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (108%) | 2,91M | 1,73M | 466k | 1,26M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Summer Court (3,73M). Melhor lucro seguro: Were Lions (2,17M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,77M | 1,67M | 467k | 1,21M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 2,17M | 1,48M | 413k | 1,06M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (67%) | 4,82M | 2,98M | 330k | 2,65M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (63%) | 4,78M | 2,40M | 434k | 1,96M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 4,71M | 2,24M | 472k | 1,77M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (48%) | 4,58M | 2,79M | 416k | 2,37M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (76%) | 4,36M | 2,21M | 545k | 1,66M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (61%) | 4,20M | 1,75M | 311k | 1,44M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (52%) | 4,10M | 2,03M | 550k | 1,48M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (61%) | 2,70M | 1,56M | 470k | 1,09M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (54%) | 2,07M | 1,16M | 425k | 731k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (51%) | 1,75M | 1,15M | 432k | 716k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (46%) | 230k | 139k | 587k | -449k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (87%) | 3,73M | 2,29M | 531k | 1,76M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (122%) | 3,34M | 2,02M | 512k | 1,51M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (115%) | 3,15M | 1,80M | 998k | 802k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (97%) | 2,96M | 1,75M | 454k | 1,30M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Summer Court (4,59M). Melhor lucro seguro: Were Lions (2,22M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 4,59M | 2,28M | 405k | 1,87M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 2,87M | 1,73M | 463k | 1,27M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 2,28M | 1,55M | 411k | 1,14M | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (50%) | 5,24M | 3,19M | 423k | 2,77M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (57%) | 4,90M | 2,46M | 424k | 2,04M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (60%) | 4,87M | 3,01M | 321k | 2,69M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | 4,79M | 2,28M | 464k | 1,82M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (68%) | 4,44M | 2,25M | 528k | 1,72M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (56%) | 4,28M | 1,78M | 306k | 1,48M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (78%) | 3,79M | 2,33M | 515k | 1,82M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (55%) | 2,76M | 1,59M | 461k | 1,13M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | 2,08M | 1,16M | 415k | 748k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (46%) | 1,78M | 1,17M | 423k | 744k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (41%) | 230k | 139k | 580k | -441k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (114%) | 3,83M | 2,19M | 1,21M | 982k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (111%) | 3,42M | 2,07M | 501k | 1,57M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (87%) | 3,02M | 1,79M | 445k | 1,35M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Summer Court (5,17M). Melhor lucro seguro: Prison -3 (2,48M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 5,17M | 2,57M | 458k | 2,11M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 4,72M | 2,88M | 398k | 2,48M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 3,30M | 2,25M | 490k | 1,76M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (32%) | 2,91M | 1,76M | 455k | 1,30M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 230k | 139k | 575k | -436k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 5,46M | 2,60M | 460k | 2,14M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (55%) | 5,07M | 3,14M | 313k | 2,82M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | 4,98M | 2,50M | 416k | 2,08M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (62%) | 4,61M | 2,33M | 523k | 1,81M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (51%) | 4,28M | 1,78M | 301k | 1,48M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (71%) | 3,92M | 2,41M | 511k | 1,90M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (54%) | 3,36M | 1,87M | 528k | 1,34M | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (80%) | 3,06M | 1,82M | 437k | 1,38M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (50%) | 2,80M | 1,61M | 455k | 1,16M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (41%) | 1,82M | 1,19M | 419k | 775k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (104%) | 3,92M | 2,24M | 1,16M | 1,08M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (102%) | 3,49M | 2,11M | 493k | 1,62M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Summer Court (5,17M). Melhor lucro seguro: Prison -3 (2,54M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (34%) | 5,17M | 2,57M | 449k | 2,12M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (35%) | 4,82M | 2,93M | 392k | 2,54M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 4,53M | 2,28M | 391k | 1,88M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 3,35M | 2,29M | 483k | 1,81M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 3,15M | 1,90M | 441k | 1,46M | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 2,20M | 1,23M | 409k | 820k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 1,86M | 1,22M | 415k | 806k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 230k | 139k | 570k | -431k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | 5,55M | 2,64M | 451k | 2,19M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 5,25M | 3,25M | 302k | 2,95M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (57%) | 4,71M | 2,38M | 515k | 1,87M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (48%) | 4,34M | 1,81M | 298k | 1,51M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (66%) | 3,97M | 2,44M | 499k | 1,94M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (73%) | 3,11M | 1,84M | 429k | 1,41M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (45%) | 2,86M | 1,65M | 450k | 1,20M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (96%) | 4,01M | 2,29M | 1,12M | 1,17M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (94%) | 3,58M | 2,16M | 488k | 1,68M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Prison -3 (5,58M). Melhor lucro seguro: Prison -3 (3,00M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 5,58M | 3,40M | 400k | 3,00M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (32%) | 5,29M | 2,63M | 438k | 2,19M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 5,10M | 2,43M | 443k | 1,99M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (36%) | 4,64M | 2,33M | 384k | 1,95M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (39%) | 4,53M | 2,81M | 253k | 2,55M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (35%) | 4,38M | 2,17M | 507k | 1,66M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (33%) | 3,46M | 2,36M | 476k | 1,88M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 3,33M | 2,01M | 423k | 1,59M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 2,21M | 1,23M | 401k | 834k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 1,89M | 1,24M | 408k | 833k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (32%) | 230k | 139k | 564k | -425k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (52%) | 4,76M | 2,41M | 499k | 1,91M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (60%) | 4,02M | 2,47M | 484k | 1,99M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (67%) | 3,15M | 1,87M | 421k | 1,45M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (42%) | 2,91M | 1,67M | 442k | 1,23M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (88%) | 4,12M | 2,35M | 1,06M | 1,29M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (88%) | 3,64M | 2,20M | 476k | 1,72M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Prison -3 (5,91M). Melhor lucro seguro: Prison -3 (3,14M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 5,91M | 3,60M | 460k | 3,14M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 5,34M | 2,64M | 576k | 2,07M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (30%) | 5,31M | 2,64M | 430k | 2,21M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 5,29M | 3,27M | 285k | 2,99M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 5,26M | 2,64M | 395k | 2,24M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 5,23M | 1,76M | 489k | 1,27M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 5,19M | 2,47M | 436k | 2,04M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 4,30M | 2,94M | 491k | 2,45M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 3,39M | 2,05M | 419k | 1,63M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 2,97M | 1,71M | 438k | 1,27M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (34%) | 2,29M | 1,28M | 399k | 881k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (32%) | 1,90M | 1,24M | 401k | 844k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (30%) | 230k | 139k | 559k | -420k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (56%) | 4,14M | 2,54M | 481k | 2,06M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (62%) | 3,18M | 1,89M | 413k | 1,47M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (82%) | 4,20M | 2,40M | 1,01M | 1,39M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (82%) | 3,72M | 2,25M | 471k | 1,78M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Nimmersatt's Dragons (6,03M). Melhor lucro seguro: Prison -3 (3,20M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 6,03M | 3,03M | 447k | 2,58M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (36%) | 6,00M | 3,65M | 451k | 3,20M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,86M | 2,79M | 429k | 2,36M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (37%) | 5,42M | 2,68M | 568k | 2,12M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (28%) | 5,39M | 2,68M | 423k | 2,25M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (212%) | 7,36M | 4,67M | 3,09M | 1,58M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (162%) | 6,15M | 3,76M | 1,66M | 2,10M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (248%) | 5,66M | 4,50M | 4,06M | 446k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 570k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (212%) | 4,48M | 2,46M | 3,78M | -1,32M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -503k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (223%) | 4,08M | 2,76M | 3,18M | -420k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -230k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (167%) | 3,94M | 2,30M | 1,39M | 904k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (100%) | 3,48M | 561k | 1,00M | -439k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -239k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (178%) | 2,64M | 1,34M | 3,03M | -1,69M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -615k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (192%) | 2,22M | 1,40M | 1,81M | -405k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (235%) | 1,76M | 938k | 2,23M | -1,30M | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Nimmersatt's Dragons (6,31M). Melhor lucro seguro: Prison -3 (3,24M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 6,31M | 3,17M | 440k | 2,73M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (33%) | 6,05M | 3,68M | 443k | 3,24M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,92M | 2,82M | 423k | 2,40M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (27%) | 5,61M | 2,78M | 423k | 2,36M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 5,55M | 2,75M | 560k | 2,19M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (200%) | 7,51M | 4,77M | 3,06M | 1,71M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (153%) | 6,28M | 3,84M | 1,62M | 2,22M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (234%) | 5,77M | 4,59M | 4,01M | 581k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 680k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (200%) | 4,56M | 2,51M | 3,74M | -1,23M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -434k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (210%) | 4,16M | 2,81M | 3,14M | -324k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -144k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (157%) | 4,00M | 2,33M | 1,35M | 979k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (94%) | 3,54M | 571k | 955k | -384k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -226k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (168%) | 2,70M | 1,37M | 3,00M | -1,63M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -568k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (181%) | 2,26M | 1,43M | 1,77M | -339k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (221%) | 1,79M | 952k | 2,18M | -1,23M | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Nimmersatt's Dragons (6,63M). Melhor lucro seguro: Prison -3 (3,41M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 6,63M | 3,33M | 450k | 2,88M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 6,63M | 3,16M | 501k | 2,66M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 6,36M | 3,87M | 463k | 3,41M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 5,94M | 2,00M | 559k | 1,44M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (25%) | 5,89M | 2,92M | 436k | 2,49M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (188%) | 7,73M | 4,91M | 3,08M | 1,83M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (144%) | 6,46M | 3,95M | 1,62M | 2,33M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (221%) | 5,94M | 4,72M | 4,02M | 705k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 781k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (188%) | 4,67M | 2,57M | 3,72M | -1,15M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -374k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (198%) | 4,27M | 2,88M | 3,13M | -241k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -67k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (148%) | 4,13M | 2,41M | 1,35M | 1,06M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (89%) | 3,63M | 585k | 929k | -344k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -215k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (158%) | 2,76M | 1,40M | 2,96M | -1,56M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -522k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (170%) | 2,31M | 1,46M | 1,74M | -283k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (209%) | 1,82M | 972k | 2,16M | -1,19M | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Cobra Bastion (6,86M). Melhor lucro seguro: Prison -3 (3,46M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 6,86M | 3,27M | 485k | 2,79M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 6,73M | 3,38M | 443k | 2,94M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (32%) | 6,43M | 3,92M | 455k | 3,46M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (37%) | 5,97M | 2,01M | 550k | 1,46M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (77%) | 7,28M | 2,91M | 685k | 2,22M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (178%) | 7,86M | 4,99M | 3,03M | 1,96M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (136%) | 6,58M | 4,02M | 1,58M | 2,45M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (209%) | 6,05M | 4,81M | 3,97M | 841k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 892k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (150%) | 5,87M | 3,42M | 2,08M | 1,34M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (178%) | 4,76M | 2,62M | 3,68M | -1,06M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -314k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (188%) | 4,34M | 2,94M | 3,08M | -146k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 18k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (84%) | 3,69M | 595k | 885k | -290k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -203k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (150%) | 2,81M | 1,42M | 2,91M | -1,49M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -468k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (161%) | 2,35M | 1,48M | 1,70M | -216k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (198%) | 1,86M | 992k | 2,13M | -1,14M | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Cobra Bastion (6,89M). Melhor lucro seguro: Prison -3 (3,54M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (36%) | 6,89M | 3,28M | 479k | 2,80M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | 6,85M | 3,44M | 437k | 3,00M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (27%) | 6,54M | 3,98M | 442k | 3,54M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 6,10M | 2,06M | 542k | 1,51M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | 7,47M | 2,98M | 651k | 2,33M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (79%) | 3,76M | 606k | 843k | -237k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -190k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (169%) | 7,99M | 5,07M | 2,99M | 2,08M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (129%) | 6,71M | 4,10M | 1,54M | 2,56M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (198%) | 6,14M | 4,88M | 3,91M | 976k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 1,02M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (143%) | 6,00M | 3,50M | 2,05M | 1,44M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (169%) | 4,87M | 2,68M | 3,65M | -970k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -248k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (178%) | 4,41M | 2,98M | 3,03M | -48k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 106k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (142%) | 2,86M | 1,45M | 2,87M | -1,42M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -416k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (153%) | 2,40M | 1,51M | 1,67M | -154k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (188%) | 1,89M | 1,01M | 2,08M | -1,08M | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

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
