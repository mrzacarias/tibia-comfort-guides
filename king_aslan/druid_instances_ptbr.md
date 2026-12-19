# Hunts instanciadas do King Aslan: druid (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um druid solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para druid e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o druid típico aguenta com segurança: 50: 362k (Cyclop Edron); 100: 1,25M (Ravenous Lava Lurker); 150: 1,89M (Hero Fortress); 200: 2,10M (Hero Fortress); 250: 2,30M (Hero Fortress); 300: 2,61M (Hero Fortress); 400: 3,29M (Were Lions); 500: 3,40M (Were Lions); 600: 4,75M (Summer Court); 800: 5,93M (Were Hyenas); 1000: 6,10M (Nimmersatt's Dragons).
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
- **Calibrado com hunts reais:** o guia separa cada kill em luta e andar + lootear. Em cinco hunts testadas de Heroes (levels mais ou menos 223 a 340), as lutas reais foram 1,6 vezes mais rápidas que as do modelo perto do level 220 e 2,05 vezes a partir do 300 (linha reta entre os dois, fixo fora disso: equipamento, Wheel e macros somam dano que o modelo não acompanha), e andar + lootear leva 0,5 segundo por kill (loot em área, instância privada cheia; o modelo conta uns 2,7). Então instâncias com lutas longas (monstros com muita vida) ganham menos que as lutas curtas dos Heroes. Só hunts de Heroes não separam as duas coisas, então o 0,5 é o valor que melhor serve às hunts das cinco vocações. Kills, XP, loot e supplies por hora seguem isso, até onde o respawn deixa; as cinco hunts ficam a até 11% do guia. Os supplies por kill caem para 82%.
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

Melhor XP segura: Cyclop Edron (362k). Melhor lucro seguro: Cyclop Edron (12k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (39%) | 362k | 110k | 99k | 12k | 2,6 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (53%) | 706k | 507k | 100k | 408k | 3,5 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (43%) | 138k | 0 | 38k | -38k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (653%) | 1,49M | 919k | 588k | 331k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (92%) | 899k | 474k | 236k | 237k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (150%) | 758k | 388k | 127k | 261k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (219%) | 472k | 249k | 344k | -94k | 1,1 | Gazer Spectre 100% |

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,25M). Melhor lucro seguro: Stonerefiner (467k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (40%) | 1,25M | 0 | 276k | -276k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -3k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (26%) | 792k | 569k | 114k | 455k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | 511k | 156k | 79k | 77k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 4: 103k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (56%) | 1,56M | 823k | 214k | 609k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (337%) | 2,26M | 1,40M | 373k | 1,02M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (94%) | 1,02M | 523k | 118k | 405k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (105%) | 964k | 510k | 326k | 183k | 1,1 | Gazer Spectre 100% |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,89M). Melhor lucro seguro: Hero Fortress (802k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (40%) | 1,89M | 997k | 195k | 802k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (28%) | 1,50M | 0 | 256k | -256k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (39%) | 1,23M | 600k | 201k | 400k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (18%) | 1,09M | 781k | 89k | 692k | 3,3 | Stonerefiner 100% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (70%) | 1,15M | 608k | 294k | 314k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (66%) | 1,06M | 545k | 109k | 436k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (98%) | 2,02M | 1,51M | 282k | 1,23M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (187%) | 1,99M | 1,07M | 387k | 685k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (253%) | 521k | 157k | 660k | -503k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

## Levels 200–250

Melhor XP segura: Hero Fortress (2,10M). Melhor lucro seguro: Hero Fortress (927k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (31%) | 2,10M | 1,11M | 181k | 927k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (27%) | 1,23M | 601k | 154k | 447k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (13%) | 1,06M | 762k | 91k | 671k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (12%) | 644k | 196k | 49k | 148k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (75%) | 2,27M | 1,70M | 258k | 1,44M | 3,1 | Werelion 51%, Werelioness 49% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (54%) | 1,28M | 675k | 276k | 399k | 1,1 | Gazer Spectre 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (49%) | 1,13M | 579k | 100k | 479k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (131%) | 2,28M | 1,23M | 358k | 873k | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (194%) | 613k | 185k | 566k | -381k | 2,7 | Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

## Levels 250–300

Melhor XP segura: Hero Fortress (2,30M). Melhor lucro seguro: Iksupan (1,49M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (25%) | 2,30M | 1,21M | 190k | 1,02M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (36%) | 2,20M | 1,71M | 226k | 1,49M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (22%) | 1,36M | 663k | 157k | 505k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (40%) | 1,22M | 627k | 101k | 526k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (72%) | 2,54M | 1,26M | 348k | 914k | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (62%) | 2,47M | 1,85M | 269k | 1,58M | 3,1 | Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (62%) | 1,61M | 543k | 320k | 222k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (44%) | 1,40M | 742k | 294k | 448k | 1,1 | Gazer Spectre 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (65%) | 1,26M | 603k | 325k | 278k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (65%) | 793k | 474k | 391k | 82k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (305%) | 4,22M | 1,68M | 1,12M | 567k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (156%) | 3,15M | 1,59M | 537k | 1,06M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (104%) | 3,04M | 1,85M | 365k | 1,48M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (115%) | 2,61M | 1,29M | 469k | 826k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (117%) | 2,61M | 1,09M | 278k | 808k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (150%) | 1,49M | 669k | 326k | 343k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (165%) | 1,31M | 836k | 301k | 535k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (126%) | 1,19M | 774k | 261k | 513k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (110%) | 1,05M | 486k | 277k | 209k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 300–350

Melhor XP segura: Hero Fortress (2,61M). Melhor lucro seguro: Iksupan (1,77M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (21%) | 2,61M | 1,37M | 204k | 1,17M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (30%) | 2,59M | 2,02M | 245k | 1,77M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (37%) | 1,79M | 948k | 341k | 607k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (18%) | 1,53M | 744k | 167k | 576k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (34%) | 1,36M | 696k | 106k | 590k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (61%) | 2,94M | 1,46M | 387k | 1,07M | 2,3 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (52%) | 2,84M | 2,13M | 298k | 1,83M | 3,1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (65%) | 2,39M | 1,15M | 471k | 677k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (52%) | 1,90M | 640k | 363k | 277k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (55%) | 944k | 564k | 441k | 123k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (256%) | 4,90M | 1,96M | 1,21M | 753k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (130%) | 3,61M | 1,83M | 563k | 1,26M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (87%) | 3,56M | 2,17M | 406k | 1,76M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (95%) | 3,11M | 1,54M | 524k | 1,01M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (99%) | 3,00M | 1,25M | 310k | 939k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (125%) | 1,78M | 798k | 369k | 429k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (139%) | 1,54M | 982k | 337k | 644k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (106%) | 1,41M | 914k | 292k | 622k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (91%) | 1,27M | 584k | 315k | 269k | 2,0 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 350–400

Melhor XP segura: Iksupan (2,64M). Melhor lucro seguro: Iksupan (1,82M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (26%) | 2,64M | 2,06M | 240k | 1,82M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (18%) | 2,61M | 1,37M | 203k | 1,17M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Seguro (32%) | 1,80M | 953k | 334k | 619k | 1,1 | Gazer Spectre 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | 1,55M | 754k | 168k | 586k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (62%) | 3,69M | 1,83M | 403k | 1,43M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (73%) | 3,65M | 2,22M | 395k | 1,83M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (73%) | 3,09M | 1,67M | 409k | 1,26M | 2,9 | Ripper Spectre 59%, Arachnophobica 41% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (45%) | 3,04M | 2,28M | 301k | 1,97M | 3,1 | Werelion 51%, Werelioness 49% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (55%) | 2,43M | 1,17M | 459k | 709k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (45%) | 1,96M | 662k | 357k | 306k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (48%) | 982k | 587k | 433k | 154k | 2,4 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (220%) | 5,06M | 2,02M | 1,17M | 846k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (111%) | 3,66M | 1,85M | 543k | 1,31M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (81%) | 3,21M | 1,59M | 512k | 1,08M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (86%) | 3,06M | 1,27M | 309k | 965k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (106%) | 1,81M | 814k | 360k | 454k | 1,7 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (88%) | 1,72M | 792k | 362k | 430k | 2,4 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (120%) | 1,64M | 1,05M | 379k | 666k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 2: 698k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (92%) | 1,49M | 967k | 294k | 673k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |

## Levels 400–450

Melhor XP segura: Were Lions (3,29M). Melhor lucro seguro: Were Lions (2,17M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (40%) | 3,29M | 2,46M | 293k | 2,17M | 3,1 | Werelion 51%, Werelioness 49% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 1,38M | 835k | 340k | 496k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (53%) | 3,84M | 1,91M | 395k | 1,51M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (63%) | 3,83M | 2,33M | 391k | 1,94M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (78%) | 3,82M | 1,59M | 316k | 1,28M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (72%) | 3,75M | 1,79M | 417k | 1,37M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (72%) | 3,51M | 1,76M | 379k | 1,38M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (70%) | 3,26M | 1,61M | 497k | 1,11M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (80%) | 2,01M | 1,16M | 389k | 770k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (49%) | 1,67M | 1,14M | 352k | 790k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (70%) | 1,59M | 886k | 360k | 526k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (68%) | 1,35M | 883k | 365k | 518k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (61%) | 177k | 107k | 470k | -363k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (112%) | 3,03M | 1,86M | 486k | 1,38M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (154%) | 2,59M | 1,57M | 448k | 1,12M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (150%) | 2,38M | 1,36M | 944k | 414k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 445k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (124%) | 2,34M | 1,39M | 396k | 993k | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Were Lions (3,29M). Melhor lucro seguro: Were Lions (2,18M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 1,41M | 854k | 334k | 520k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (72%) | 5,06M | 3,13M | 365k | 2,77M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (56%) | 3,94M | 2,40M | 382k | 2,01M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (70%) | 3,93M | 1,64M | 310k | 1,33M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (46%) | 3,85M | 1,91M | 383k | 1,53M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (63%) | 3,83M | 1,83M | 409k | 1,42M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (63%) | 3,63M | 1,82M | 372k | 1,45M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (62%) | 3,38M | 1,67M | 488k | 1,18M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (70%) | 2,07M | 1,19M | 382k | 811k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (44%) | 1,76M | 1,20M | 351k | 850k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (62%) | 1,62M | 902k | 352k | 550k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (60%) | 1,35M | 887k | 354k | 533k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (54%) | 177k | 107k | 463k | -357k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (99%) | 3,09M | 1,90M | 471k | 1,43M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (138%) | 2,69M | 1,62M | 440k | 1,18M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (133%) | 2,46M | 1,40M | 899k | 505k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (110%) | 2,38M | 1,41M | 386k | 1,03M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Were Lions (3,40M). Melhor lucro seguro: Were Lions (2,23M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 2,23M | 1,35M | 382k | 966k | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 1,77M | 1,21M | 342k | 865k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (67%) | 5,13M | 3,18M | 354k | 2,82M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (66%) | 4,18M | 2,10M | 388k | 1,71M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (49%) | 4,04M | 2,46M | 373k | 2,09M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (63%) | 4,02M | 1,68M | 304k | 1,37M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (76%) | 4,02M | 2,03M | 506k | 1,53M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (56%) | 3,98M | 1,90M | 401k | 1,49M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (55%) | 3,50M | 1,73M | 478k | 1,25M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (62%) | 2,14M | 1,23M | 377k | 857k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (55%) | 1,68M | 939k | 349k | 590k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (53%) | 1,42M | 927k | 352k | 575k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (47%) | 177k | 107k | 457k | -350k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (89%) | 3,21M | 1,97M | 464k | 1,51M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (125%) | 2,76M | 1,67M | 431k | 1,24M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (119%) | 2,55M | 1,46M | 857k | 601k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (98%) | 2,43M | 1,44M | 376k | 1,06M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Summer Court (4,12M). Melhor lucro seguro: Were Lions (2,30M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (38%) | 4,12M | 2,05M | 370k | 1,68M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 2,32M | 1,40M | 379k | 1,02M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 1,87M | 1,27M | 342k | 932k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (60%) | 5,20M | 3,22M | 346k | 2,87M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (52%) | 4,73M | 2,88M | 388k | 2,49M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (60%) | 4,31M | 2,16M | 380k | 1,78M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (58%) | 4,13M | 1,72M | 300k | 1,42M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (68%) | 4,11M | 2,08M | 492k | 1,58M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | 4,06M | 1,93M | 395k | 1,54M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (80%) | 3,27M | 2,01M | 451k | 1,56M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (56%) | 2,19M | 1,26M | 370k | 890k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | 1,69M | 945k | 340k | 604k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (47%) | 1,44M | 942k | 344k | 598k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (42%) | 177k | 107k | 451k | -345k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (118%) | 3,14M | 1,80M | 1,05M | 750k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (114%) | 2,84M | 1,72M | 423k | 1,29M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (89%) | 2,48M | 1,47M | 369k | 1,10M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Summer Court (4,75M). Melhor lucro seguro: Were Lions (2,31M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 4,75M | 2,36M | 427k | 1,93M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 4,19M | 2,55M | 359k | 2,19M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (33%) | 2,35M | 1,42M | 373k | 1,05M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 1,88M | 1,28M | 335k | 945k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 177k | 107k | 447k | -340k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (55%) | 5,50M | 3,41M | 342k | 3,06M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 4,69M | 2,24M | 398k | 1,84M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (54%) | 4,38M | 2,20M | 374k | 1,83M | 3,9 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (62%) | 4,29M | 2,17M | 491k | 1,68M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (53%) | 4,13M | 1,72M | 295k | 1,42M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (73%) | 3,39M | 2,09M | 449k | 1,64M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (51%) | 2,22M | 1,28M | 365k | 915k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (45%) | 1,76M | 980k | 340k | 641k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (43%) | 1,47M | 966k | 342k | 624k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (108%) | 3,22M | 1,84M | 1,01M | 829k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (105%) | 2,90M | 1,75M | 417k | 1,34M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (81%) | 2,52M | 1,49M | 363k | 1,13M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Summer Court (4,75M). Melhor lucro seguro: Were Lions (2,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (35%) | 4,75M | 2,36M | 419k | 1,94M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (36%) | 4,29M | 2,61M | 354k | 2,25M | 3,3 | Demon Outcast 50%, Dark Torturer 24%, Energy Elemental 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 2,84M | 1,94M | 415k | 1,53M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (31%) | 2,40M | 1,45M | 370k | 1,08M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 1,51M | 989k | 339k | 651k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 177k | 107k | 443k | -337k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 5,80M | 3,59M | 335k | 3,25M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | 4,86M | 2,44M | 383k | 2,06M | 4,3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (51%) | 4,78M | 2,28M | 391k | 1,89M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (57%) | 4,41M | 2,23M | 487k | 1,74M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (49%) | 4,20M | 1,75M | 292k | 1,46M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (67%) | 3,44M | 2,12M | 439k | 1,68M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (74%) | 2,56M | 1,52M | 357k | 1,16M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (47%) | 2,27M | 1,31M | 361k | 946k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (41%) | 1,79M | 1,00M | 336k | 664k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (99%) | 3,30M | 1,88M | 974k | 910k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (97%) | 2,98M | 1,80M | 413k | 1,39M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Prison -3 (5,10M). Melhor lucro seguro: Prison -3 (2,73M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 5,10M | 3,10M | 371k | 2,73M | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (33%) | 4,88M | 2,42M | 409k | 2,01M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (39%) | 4,72M | 2,92M | 266k | 2,65M | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 4,35M | 2,07M | 380k | 1,69M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,05M | 2,03M | 341k | 1,69M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (31%) | 3,80M | 2,84M | 297k | 2,55M | 3,5 | Werelion 51%, Werelioness 49% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 2,94M | 2,01M | 410k | 1,60M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 2,64M | 1,59M | 360k | 1,23M | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 1,80M | 1,01M | 330k | 677k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (36%) | 1,54M | 1,01M | 333k | 673k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 177k | 107k | 438k | -332k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (52%) | 4,47M | 2,26M | 472k | 1,79M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (62%) | 3,49M | 2,15M | 427k | 1,72M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (69%) | 2,60M | 1,54M | 350k | 1,19M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (43%) | 2,31M | 1,33M | 355k | 976k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (91%) | 3,39M | 1,94M | 926k | 1,01M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (90%) | 3,03M | 1,83M | 403k | 1,43M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Were Hyenas (5,85M). Melhor lucro seguro: Were Hyenas (3,30M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 5,85M | 3,62M | 317k | 3,30M | 5,5 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 5,46M | 3,33M | 430k | 2,89M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (31%) | 4,90M | 2,43M | 402k | 2,03M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 4,56M | 1,54M | 430k | 1,11M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 4,43M | 2,11M | 375k | 1,74M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 4,13M | 2,07M | 337k | 1,74M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (32%) | 2,97M | 2,02M | 405k | 1,62M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 2,76M | 1,67M | 346k | 1,32M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 2,36M | 1,36M | 352k | 1,01M | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (34%) | 1,87M | 1,05M | 329k | 716k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (33%) | 1,54M | 1,01M | 327k | 682k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (30%) | 177k | 107k | 435k | -328k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (48%) | 4,47M | 2,26M | 461k | 1,80M | 2,7 | Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (57%) | 3,61M | 2,22M | 426k | 1,79M | 3,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (64%) | 2,62M | 1,56M | 344k | 1,21M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (85%) | 3,47M | 1,98M | 887k | 1,10M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (84%) | 3,11M | 1,88M | 400k | 1,48M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Were Hyenas (5,93M). Melhor lucro seguro: Were Hyenas (3,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 5,93M | 3,67M | 310k | 3,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (37%) | 5,56M | 3,39M | 423k | 2,96M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,09M | 2,42M | 375k | 2,05M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (29%) | 4,99M | 2,48M | 397k | 2,08M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 4,80M | 2,38M | 510k | 1,87M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (207%) | 6,06M | 3,85M | 2,52M | 1,33M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (158%) | 5,01M | 3,06M | 1,33M | 1,73M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (242%) | 4,55M | 3,62M | 3,17M | 453k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 524k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (211%) | 3,55M | 1,95M | 3,01M | -1,06M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -400k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (222%) | 3,23M | 2,18M | 2,51M | -330k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -180k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (171%) | 3,13M | 1,83M | 1,15M | 677k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (180%) | 2,06M | 1,05M | 2,42M | -1,38M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -510k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (90%) | 1,76M | 284k | 471k | -187k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (194%) | 1,73M | 1,09M | 1,44M | -346k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (236%) | 1,37M | 728k | 1,75M | -1,02M | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Were Hyenas (5,93M). Melhor lucro seguro: Were Hyenas (3,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (37%) | 5,93M | 3,67M | 305k | 3,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 5,62M | 3,42M | 416k | 3,01M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (39%) | 5,57M | 2,79M | 410k | 2,38M | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (27%) | 5,24M | 2,60M | 400k | 2,20M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,14M | 2,45M | 370k | 2,08M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (195%) | 6,20M | 3,94M | 2,50M | 1,44M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (148%) | 5,12M | 3,13M | 1,30M | 1,83M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (228%) | 4,64M | 3,69M | 3,13M | 563k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 611k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (198%) | 3,62M | 1,99M | 2,98M | -983k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -346k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (208%) | 3,29M | 2,22M | 2,48M | -254k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -112k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (161%) | 3,18M | 1,86M | 1,12M | 737k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (170%) | 2,11M | 1,07M | 2,40M | -1,33M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -474k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (84%) | 1,79M | 289k | 467k | -177k | 1,2 | Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (182%) | 1,76M | 1,11M | 1,41M | -295k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (222%) | 1,38M | 738k | 1,71M | -974k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Nimmersatt's Dragons (5,88M). Melhor lucro seguro: Were Hyenas (3,28M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 5,88M | 2,95M | 406k | 2,54M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (35%) | 5,77M | 3,57M | 295k | 3,28M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (35%) | 5,70M | 3,47M | 419k | 3,05M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (26%) | 5,31M | 2,64M | 400k | 2,24M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 5,23M | 2,49M | 368k | 2,12M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (184%) | 6,27M | 3,98M | 2,47M | 1,51M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (140%) | 5,20M | 3,18M | 1,28M | 1,90M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (215%) | 4,73M | 3,76M | 3,11M | 656k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 692k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (162%) | 4,65M | 2,71M | 1,77M | 938k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (187%) | 3,68M | 2,03M | 2,94M | -915k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -298k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (197%) | 3,35M | 2,27M | 2,45M | -187k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -52k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (89%) | 2,84M | 458k | 735k | -277k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -168k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (160%) | 2,14M | 1,09M | 2,36M | -1,27M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -437k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (172%) | 1,80M | 1,13M | 1,38M | -250k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (210%) | 1,41M | 752k | 1,69M | -937k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Nimmersatt's Dragons (5,98M). Melhor lucro seguro: Were Hyenas (3,28M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (37%) | 5,98M | 3,00M | 400k | 2,60M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 5,89M | 2,81M | 418k | 2,39M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (33%) | 5,77M | 3,51M | 413k | 3,10M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (32%) | 5,77M | 3,57M | 290k | 3,28M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (79%) | 6,45M | 2,58M | 644k | 1,93M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (174%) | 6,39M | 4,06M | 2,44M | 1,62M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (132%) | 5,30M | 3,24M | 1,25M | 1,99M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (204%) | 4,82M | 3,84M | 3,07M | 765k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 793k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (154%) | 4,73M | 2,76M | 1,74M | 1,02M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (177%) | 3,76M | 2,07M | 2,91M | -844k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -251k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (186%) | 3,41M | 2,31M | 2,42M | -112k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 15k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (84%) | 2,89M | 466k | 701k | -235k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -159k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (151%) | 2,18M | 1,11M | 2,32M | -1,21M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -395k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (163%) | 1,83M | 1,15M | 1,35M | -198k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (198%) | 1,44M | 768k | 1,67M | -898k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Nimmersatt's Dragons (6,10M). Melhor lucro seguro: Were Hyenas (3,29M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 6,10M | 3,06M | 395k | 2,67M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,91M | 2,82M | 412k | 2,40M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (28%) | 5,89M | 3,58M | 402k | 3,18M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (30%) | 5,77M | 3,57M | 286k | 3,29M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (75%) | 6,65M | 2,65M | 616k | 2,04M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (80%) | 2,95M | 475k | 668k | -193k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -149k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (165%) | 6,50M | 4,12M | 2,40M | 1,72M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (125%) | 5,40M | 3,30M | 1,22M | 2,08M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (193%) | 4,90M | 3,90M | 3,02M | 873k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (146%) | 4,84M | 2,82M | 1,71M | 1,11M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (168%) | 3,84M | 2,12M | 2,89M | -776k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -200k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (177%) | 3,47M | 2,35M | 2,38M | -35k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 84k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (144%) | 2,23M | 1,13M | 2,29M | -1,16M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -355k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (154%) | 1,87M | 1,18M | 1,33M | -150k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (188%) | 1,46M | 779k | 1,63M | -852k | 2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |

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
