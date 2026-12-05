# Hunts instanciadas do King Aslan: monk (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um monk solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para monk e calibrado com hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o monk típico aguenta com segurança: 50: 198k (Cyclop Edron); 100: 715k (Stonerefiner); 150: 2,14M (Ravenous Lava Lurker); 200: 2,08M (Hero Fortress); 250: 2,10M (Hero Fortress); 300: 2,81M (Asura Mirror); 400: 4,24M (Asura Mirror); 500: 4,49M (Asura Mirror); 600: 5,29M (Winter Court); 800: 6,58M (Winter Court); 1000: 7,33M (Winter Court).
- **Perigo:** um monk tem mais ou menos dois terços da vida de um knight e luta colado. Instâncias que batem forte demais ficam **Difíceis** (a pior rodada tira de 40% a 80% da sua vida) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O monk testado caçou a instância de Heroes mais ou menos nos levels 206 a 217, onde ela aparece como Segura (uns 33% no 200).
- **O bond elemental da arma decide muito.** Uma arma de monk transforma o seu dano no elemento do bond dela. Nas hunts de Heroes testadas, uma arma com bond de earth (sai of enlightenment) matou um terço mais devagar que uma física (pair of iron fists, 8,9k nos NPCs), porque Heroes recebem 50% de earth e 90% de físico. Os números usam bond físico; as Notas avisam quando os monstros de uma instância recebem bem mais earth ou energy, e lá esse bond serve melhor.
- **O macro que os números usam** (o macro helper do King Aslan, 5 slots de ataque):
  1. Sweeping Takedown (`exori mas nia`) com 2+ (a partir do level 60), primeiro.
  2. Greater Flurry of Blows (`exori gran mas pug`) com 3+ (a partir do 90).
  3. Flurry of Blows (`exori mas pug`) com 3+.
  4. Thousand Fist Blows (`exori mas amp pug`) com 3+ (a partir do 120).
  5. Chained Penance (`exori med pug`) com 1+ (a partir do 70). Abaixo do 70, Double Jab (`exori pug`) com 1+ e Greater Tiger Clash (`exori nia`) com 2+ ocupam os slots livres.
  - Stance: Virtue of Justice (`utito virtu`). Virtue of Harmony e Virtue of Sustain mataram 9% e 14% mais devagar no simulador.
  - Cura: `exura` com 95% de vida, `exura gran` com 85%, `exura gran tio` com 65%; great mana potion com 60% de mana, strong health potion com 50% de vida. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **Por que o Sweeping Takedown vem primeiro:** spenders gastam toda a sua harmony (até 5 pontos, +8% a +128% de dano) e cortam o cooldown dos builders em 2 segundos por ponto. As hunts testadas só soltavam ele com 4+, então com 3 monstros a harmony ficava cheia e parada. Um simulador de puxadas da hunt testada deu a essa ordem 7% a 14% mais kills e uns 10% menos supplies por kill; ainda não foi testado no jogo.
- **Sem imbuements nos números** (como nas hunts testadas).
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 2,5 vezes mais devagar que o monk testado com a arma física (level ~213 a 217, fist 88; o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia). Com o macro do guia (+10% no simulador), kills, XP, loot e supplies por hora são 2,8 vezes os do modelo, até onde o respawn deixa; os supplies por kill caem para 70%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um monk típico: fist fighting na curva de skill dos guias públicos, magic level como o de um paladin, o equipamento de monk das estimativas públicas, a vida da Roda do Destino, a melhor arma de fist que um NPC vende abaixo do level 80 e um pair of iron fists (ataque 38, bond físico) a partir do 80, sem imbuements. O dano das magias usa as fórmulas de monk do Canary (o King Aslan roda em Canary): base power x fist fighting x ataque da arma mais level / 5, a harmony como o Canary conta, e o Thousand Fist Blows (que não está no Canary) pelo base power do TibiaWiki. Cada ponto de harmony ganho ou gasto cura um pouco; os números contam isso.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é a pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90, com cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), como parte da sua vida (meio box, como nas hunts testadas: melee inteiro de no máximo 5 monstros). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O monk típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas) e continua com a arma do level 80, então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes) com sai of enlightenment (bond de earth), level 206, fist 88, 19,5 minutos, dezembro de 2026: 330 kills (Hero 137, Vicious Squire 112, Renegade Knight 48, Vile Grandmaster 30, Lich 3) = 1.016 por hora, **1,14M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki), 252k de supplies e 612k de cura por hora; o loot valeu uns 633k por hora em preço de NPC. O macro testado: Greater Flurry of Blows, Flurry of Blows e Thousand Fist Blows com 3+, Sweeping Takedown com 4+, Chained Penance com 1+; cura `exura gran` 85%, `exura gran tio` 70%; Virtue of Justice; meio box, sem imbuements.
- **Hero Fortress de novo**, o mesmo monk e sai logo depois, level ~210 a 213, 16,2 minutos: 315 kills = 1.165 por hora, **1,31M de Raw XP por hora**, 256k de supplies e 594k de cura por hora; loot de uns 651k por hora em preço de NPC.
- **Hero Fortress com pair of iron fists** (bond físico, ataque 38), o mesmo monk logo depois, level ~213 a 217, 15,8 minutos: 433 kills (Hero 180, Vicious Squire 153, Renegade Knight 60, Vile Grandmaster 36, Lich 4) = 1.648 por hora, **1,84M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 235k de supplies (143 por kill contra 234 com a sai) e 515k de cura por hora; loot de uns 775k por hora em preço de NPC. O modelo antes da calibração, no 215: 668 kills por hora e 163 gold de potions por kill. Esta hunt define o ritmo e os supplies; as hunts com a sai conferem (os supplies por kill batem; o modelo lê o bond de earth um pouco mais leve do que as hunts mostraram).
- Para comparar, na mesma instância: um knight level 235 fez 1,70M de Raw XP por hora (1,96M com Blood Rage), um sorcerer level 214 a 225 uns 1,9M, um paladin level 211 a 227 com diamond arrows uns 1,98M (os outros guias).

## Levels 50–100

Melhor XP segura: Cyclop Edron (198k). Melhor lucro seguro: Cyclop Edron (12k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (36%) | 198k | 60k | 55k | 5k | 2,2 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (61%) | 483k | 347k | 87k | 259k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (68%) | 461k | 236k | 161k | 75k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (55%) | 408k | 0 | 200k | -200k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (517%) | 546k | 338k | 1,57M | -1,23M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -1,19M/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (100%) | 192k | 101k | 600k | -499k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vicious Squire 25%, Renegade Knight 23%, Vile Grandmaster 18% |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Stonerefiner (715k). Melhor lucro seguro: Stonerefiner (420k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (30%) | 715k | 513k | 93k | 420k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (39%) | 695k | 356k | 111k | 245k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (28%) | 428k | 0 | 89k | -89k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (25%) | 340k | 104k | 67k | 37k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (59%) | 1,53M | 808k | 282k | 526k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (276%) | 2,90M | 1,79M | 1,00M | 791k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

Sem números aqui: Gazer Spectre.

## Levels 150–200

Melhor XP segura: Ravenous Lava Lurker (2,14M). Melhor lucro seguro: Hero Fortress (673k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (29%) | 2,14M | 0 | 411k | -411k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -47k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (40%) | 1,72M | 906k | 233k | 673k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (29%) | 792k | 406k | 103k | 303k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (21%) | 773k | 555k | 98k | 457k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (17%) | 386k | 118k | 64k | 53k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Difícil (44%) | 1,29M | 631k | 186k | 446k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (105%) | 2,22M | 1,66M | 550k | 1,11M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (152%) | 1,29M | 698k | 823k | -125k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Hero Fortress (2,08M). Melhor lucro seguro: Hero Fortress (882k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (33%) | 2,08M | 1,09M | 213k | 882k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (22%) | 1,64M | 0 | 252k | -252k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -20k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (33%) | 1,39M | 678k | 167k | 511k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 899k | 646k | 109k | 537k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (22%) | 894k | 458k | 107k | 351k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (12%) | 431k | 131k | 71k | 61k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (78%) | 2,42M | 1,81M | 472k | 1,34M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (111%) | 1,49M | 803k | 724k | 79k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Hero Fortress (2,10M). Melhor lucro seguro: Iksupan (1,33M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (26%) | 2,10M | 1,11M | 191k | 916k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 2,01M | 849k | 333k | 516k | 1,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | 2,00M | 1,56M | 231k | 1,33M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (26%) | 1,41M | 690k | 151k | 539k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (12%) | 899k | 646k | 109k | 537k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (18%) | 894k | 458k | 107k | 351k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (63%) | 2,55M | 1,91M | 431k | 1,48M | 3,1 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (55%) | 2,51M | 1,63M | 536k | 1,10M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (75%) | 2,39M | 1,43M | 611k | 821k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (66%) | 2,01M | 1,28M | 350k | 932k | 1,7 | Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (65%) | 1,55M | 523k | 527k | -4k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (73%) | 1,16M | 557k | 533k | 24k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (195%) | 4,82M | 1,93M | 2,24M | -317k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 4: -246k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (98%) | 4,20M | 2,08M | 937k | 1,14M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (81%) | 3,36M | 1,67M | 699k | 971k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (96%) | 2,82M | 1,72M | 987k | 729k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (121%) | 2,07M | 1,05M | 1,48M | -427k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (114%) | 1,20M | 540k | 692k | -152k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (93%) | 114k | 58k | 878k | -820k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; recebe 43% do dano físico, mas 94% de earth: uma arma com bond de earth serve melhor |

## Levels 300–350

Melhor XP segura: Asura Mirror (2,81M). Melhor lucro seguro: Iksupan (1,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 2,81M | 1,19M | 401k | 787k | 2,4 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (22%) | 2,16M | 1,14M | 177k | 962k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (29%) | 2,02M | 1,57M | 215k | 1,36M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (22%) | 1,41M | 690k | 149k | 540k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | 899k | 646k | 109k | 537k | 3,3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (68%) | 3,49M | 1,73M | 626k | 1,11M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (46%) | 2,64M | 1,72M | 496k | 1,22M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (52%) | 2,61M | 1,96M | 392k | 1,56M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (62%) | 2,53M | 1,52M | 574k | 944k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (55%) | 2,11M | 1,35M | 327k | 1,02M | 1,7 | Fury 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (71%) | 2,10M | 1,01M | 825k | 181k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (74%) | 1,65M | 892k | 607k | 285k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (54%) | 1,63M | 550k | 492k | 58k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (163%) | 5,04M | 2,01M | 2,17M | -154k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 4: -86k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (82%) | 4,41M | 2,18M | 870k | 1,31M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (87%) | 3,97M | 2,42M | 851k | 1,57M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (101%) | 2,17M | 1,10M | 1,40M | -302k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (96%) | 1,28M | 572k | 641k | -68k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (84%) | 38k | 19k | 342k | -323k | 2,4 | Gazer Spectre 43%, Ripper Spectre 27%, Arachnophobica 21%; recebe 36% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -250k/h |

## Levels 350–400

Melhor XP segura: Asura Mirror (3,74M). Melhor lucro seguro: Iksupan (1,41M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 3,74M | 1,58M | 366k | 1,21M | 2,9 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (39%) | 2,74M | 1,78M | 461k | 1,32M | 2,7 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (19%) | 2,21M | 1,17M | 174k | 992k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (25%) | 2,07M | 1,61M | 203k | 1,41M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (19%) | 1,44M | 700k | 140k | 560k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | 906k | 651k | 102k | 549k | 3,3 | Stonerefiner 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (70%) | 4,56M | 2,26M | 791k | 1,46M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (75%) | 4,12M | 2,51M | 771k | 1,74M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (58%) | 3,64M | 1,80M | 582k | 1,22M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (45%) | 2,68M | 2,01M | 360k | 1,65M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (53%) | 2,64M | 1,58M | 537k | 1,04M | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (61%) | 2,19M | 1,05M | 752k | 297k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (48%) | 2,16M | 1,38M | 293k | 1,09M | 1,7 | Fury 100% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (64%) | 1,74M | 937k | 553k | 384k | 2,9 | Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (47%) | 1,73M | 582k | 465k | 116k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (72%) | 127k | 64k | 496k | -432k | 2,4 | Gazer Spectre 43%, Ripper Spectre 27%, Arachnophobica 21%; recebe 36% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -277k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (140%) | 5,24M | 2,09M | 2,09M | 9k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 4: 73k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (91%) | 2,67M | 1,20M | 955k | 241k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (87%) | 2,26M | 1,14M | 1,32M | -179k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor |

## Levels 400–450

Melhor XP segura: Asura Mirror (4,24M). Melhor lucro seguro: Were Lions (1,80M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 4,24M | 1,79M | 372k | 1,42M | 3,5 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 1,51M | 914k | 387k | 526k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (62%) | 4,84M | 2,40M | 758k | 1,64M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (69%) | 4,33M | 2,64M | 882k | 1,75M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,91M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (74%) | 4,33M | 2,68M | 572k | 2,11M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (73%) | 4,28M | 2,04M | 807k | 1,23M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (70%) | 4,22M | 2,12M | 797k | 1,32M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (51%) | 3,84M | 1,90M | 560k | 1,34M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (58%) | 3,40M | 2,06M | 749k | 1,31M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (68%) | 2,49M | 1,39M | 844k | 545k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (57%) | 2,04M | 1,39M | 681k | 713k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (66%) | 1,77M | 1,02M | 585k | 433k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (57%) | 1,45M | 873k | 479k | 394k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (59%) | 1,15M | 755k | 509k | 246k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (88%) | 3,79M | 2,25M | 1,06M | 1,19M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (105%) | 3,13M | 1,79M | 1,81M | -26k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (81%) | 3,01M | 1,85M | 945k | 909k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Asura Mirror (4,42M). Melhor lucro seguro: Were Lions (1,89M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 4,42M | 1,87M | 360k | 1,51M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 1,57M | 949k | 367k | 581k | 1,2 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (62%) | 5,59M | 2,77M | 897k | 1,87M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (63%) | 4,50M | 2,26M | 804k | 1,45M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (61%) | 4,49M | 2,73M | 812k | 1,92M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,06M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (65%) | 4,41M | 2,10M | 741k | 1,36M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (66%) | 4,35M | 2,69M | 527k | 2,16M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (51%) | 4,29M | 2,13M | 567k | 1,56M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (78%) | 3,94M | 2,34M | 1,00M | 1,33M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (52%) | 3,51M | 2,12M | 685k | 1,43M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (73%) | 3,10M | 1,91M | 881k | 1,03M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (61%) | 2,55M | 1,42M | 777k | 648k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (51%) | 2,10M | 1,44M | 643k | 792k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (58%) | 1,83M | 1,05M | 533k | 522k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (51%) | 1,52M | 917k | 459k | 457k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (52%) | 1,19M | 782k | 483k | 299k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (93%) | 3,26M | 1,86M | 1,75M | 110k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Asura Mirror (4,49M). Melhor lucro seguro: Were Lions (1,95M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 4,49M | 1,90M | 334k | 1,56M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (34%) | 3,34M | 2,17M | 418k | 1,75M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 2,50M | 1,51M | 499k | 1,01M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 1,41M | 965k | 413k | 552k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (56%) | 5,73M | 2,84M | 819k | 2,02M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (55%) | 4,62M | 2,81M | 738k | 2,08M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,17M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (57%) | 4,60M | 2,31M | 731k | 1,58M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (58%) | 4,56M | 2,17M | 676k | 1,50M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (59%) | 4,41M | 2,73M | 490k | 2,24M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (71%) | 4,05M | 2,40M | 934k | 1,47M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (55%) | 3,97M | 2,40M | 786k | 1,62M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (65%) | 3,21M | 1,98M | 820k | 1,16M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (55%) | 2,64M | 1,47M | 714k | 760k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (56%) | 2,32M | 1,40M | 617k | 782k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (53%) | 1,91M | 1,10M | 505k | 593k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (47%) | 1,26M | 823k | 464k | 360k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (88%) | 3,45M | 1,97M | 1,78M | 196k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 250k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Asura Mirror (4,58M). Melhor lucro seguro: Were Lions (2,05M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (33%) | 4,58M | 1,93M | 315k | 1,62M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 4,18M | 2,08M | 475k | 1,60M | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 2,58M | 1,56M | 480k | 1,08M | 1,9 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (37%) | 1,46M | 999k | 395k | 604k | 1,6 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (51%) | 5,89M | 2,91M | 746k | 2,17M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | 4,73M | 2,38M | 665k | 1,71M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (50%) | 4,71M | 2,87M | 669k | 2,20M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,26M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (53%) | 4,66M | 2,22M | 640k | 1,58M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (54%) | 4,59M | 2,84M | 458k | 2,38M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (64%) | 4,19M | 2,49M | 879k | 1,61M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (50%) | 4,10M | 2,48M | 728k | 1,75M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (55%) | 3,70M | 2,06M | 754k | 1,31M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (80%) | 3,57M | 2,04M | 1,71M | 331k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 385k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (59%) | 3,31M | 2,04M | 758k | 1,28M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (58%) | 3,15M | 1,81M | 906k | 906k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (51%) | 2,40M | 1,45M | 592k | 855k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (43%) | 1,30M | 849k | 442k | 408k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (5,29M). Melhor lucro seguro: Were Lions (2,13M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 5,29M | 2,62M | 542k | 2,07M | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (30%) | 4,69M | 1,98M | 297k | 1,69M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 4,67M | 2,32M | 479k | 1,84M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (39%) | 3,82M | 2,31M | 567k | 1,74M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 3,65M | 2,22M | 593k | 1,63M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 3,44M | 1,72M | 549k | 1,17M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 3,14M | 1,90M | 439k | 1,46M | 2,1 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 2,34M | 1,59M | 564k | 1,03M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 1,67M | 1,01M | 396k | 613k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 1,33M | 872k | 420k | 452k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (49%) | 4,83M | 2,30M | 613k | 1,69M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 4,64M | 2,87M | 425k | 2,44M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (59%) | 4,28M | 2,54M | 807k | 1,73M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (51%) | 3,78M | 2,11M | 681k | 1,43M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (73%) | 3,71M | 2,12M | 1,65M | 469k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 522k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (55%) | 3,42M | 2,10M | 699k | 1,40M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (54%) | 3,24M | 1,86M | 844k | 1,02M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (5,46M). Melhor lucro seguro: Were Lions (2,18M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (38%) | 5,46M | 2,70M | 522k | 2,18M | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (28%) | 4,81M | 2,03M | 279k | 1,75M | 4,3 | Dawnfire Asura 37%, Midnight Asura 28%, Hellspawn 26% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (36%) | 4,78M | 2,37M | 456k | 1,92M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 4,54M | 2,17M | 540k | 1,63M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (36%) | 3,91M | 2,37M | 540k | 1,83M | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (37%) | 3,51M | 1,76M | 522k | 1,24M | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 3,30M | 1,99M | 422k | 1,57M | 2,3 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (35%) | 2,39M | 1,63M | 538k | 1,09M | 2,3 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 2,11M | 1,22M | 443k | 774k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 1,76M | 980k | 376k | 603k | 1,4 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 1,73M | 1,05M | 380k | 665k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (36%) | 1,37M | 901k | 402k | 499k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (76%) | 6,23M | 2,49M | 1,64M | 852k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 912k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (46%) | 4,66M | 2,88M | 396k | 2,49M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (54%) | 4,41M | 2,61M | 747k | 1,87M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (68%) | 3,83M | 2,19M | 1,58M | 605k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 658k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (58%) | 3,65M | 2,24M | 729k | 1,51M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Winter Court (6,33M). Melhor lucro seguro: Prison -3 (2,56M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 6,33M | 3,14M | 595k | 2,54M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 5,08M | 3,09M | 577k | 2,51M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,56M/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 5,05M | 1,70M | 578k | 1,12M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 4,97M | 2,50M | 534k | 1,96M | 4,3 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (33%) | 4,87M | 2,42M | 435k | 1,98M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (36%) | 4,63M | 2,21M | 518k | 1,69M | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (40%) | 4,45M | 2,69M | 575k | 2,12M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 3,57M | 2,44M | 592k | 1,84M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 3,52M | 2,12M | 419k | 1,70M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 2,96M | 1,65M | 577k | 1,07M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 2,61M | 1,57M | 524k | 1,05M | 1,9 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 2,17M | 1,25M | 427k | 823k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 1,41M | 927k | 387k | 539k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (70%) | 6,41M | 2,56M | 1,58M | 977k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,04M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (51%) | 4,50M | 2,67M | 691k | 1,98M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (63%) | 3,94M | 2,25M | 1,52M | 729k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 781k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (54%) | 3,71M | 2,28M | 668k | 1,62M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (6,47M). Melhor lucro seguro: Prison -3 (2,67M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (38%) | 6,47M | 3,20M | 566k | 2,64M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 5,32M | 2,67M | 555k | 2,11M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (37%) | 5,22M | 3,18M | 551k | 2,63M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,67M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 5,17M | 2,46M | 540k | 1,92M | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 5,09M | 1,71M | 549k | 1,17M | 2,9 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (31%) | 4,96M | 2,46M | 412k | 2,05M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (37%) | 4,53M | 2,74M | 548k | 2,19M | 4,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 4,07M | 2,27M | 589k | 1,68M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 3,61M | 2,46M | 564k | 1,90M | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 3,61M | 2,18M | 403k | 1,77M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (39%) | 3,26M | 1,96M | 489k | 1,47M | 2,2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 2,46M | 1,61M | 617k | 994k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 2,23M | 1,28M | 409k | 873k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (66%) | 6,45M | 2,58M | 1,42M | 1,16M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (47%) | 4,66M | 2,76M | 636k | 2,12M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (59%) | 4,05M | 2,31M | 1,45M | 861k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 913k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (50%) | 3,82M | 2,35M | 610k | 1,74M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (6,58M). Melhor lucro seguro: Prison -3 (2,74M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (35%) | 6,58M | 3,26M | 537k | 2,72M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,54M | 2,64M | 543k | 2,10M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 5,47M | 2,75M | 532k | 2,21M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (40%) | 5,39M | 1,82M | 542k | 1,28M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (62%) | 6,67M | 2,66M | 1,43M | 1,24M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,30M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (66%) | 3,43M | 553k | 1,35M | -793k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -248k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (104%) | 6,11M | 3,73M | 2,18M | 1,56M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (123%) | 5,74M | 3,64M | 3,42M | 220k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 3: 240k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (145%) | 5,68M | 3,03M | 4,68M | -1,65M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,04M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (143%) | 5,50M | 3,72M | 3,60M | 125k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 3: 227k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (147%) | 5,28M | 4,20M | 4,43M | -227k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: -12k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (106%) | 4,48M | 2,61M | 2,49M | 124k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (104%) | 3,48M | 1,77M | 3,03M | -1,26M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -521k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (112%) | 2,26M | 1,43M | 1,90M | -474k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (122%) | 2,19M | 1,21M | 4,01M | -2,80M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,47M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (6,70M). Melhor lucro seguro: Prison -3 (2,83M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (33%) | 6,70M | 3,31M | 511k | 2,80M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 5,66M | 2,70M | 535k | 2,16M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (38%) | 5,57M | 1,88M | 524k | 1,35M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (58%) | 6,79M | 2,71M | 1,28M | 1,43M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (52%) | 6,21M | 3,68M | 565k | 3,12M | 3,7 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (62%) | 3,54M | 571k | 1,30M | -731k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -218k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (98%) | 6,24M | 3,81M | 2,10M | 1,71M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (116%) | 5,89M | 3,74M | 3,35M | 384k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (137%) | 5,83M | 3,11M | 4,59M | -1,48M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -950k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (135%) | 5,65M | 3,82M | 3,53M | 293k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 3: 391k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (139%) | 5,43M | 4,32M | 4,36M | -42k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 162k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (100%) | 4,59M | 2,68M | 2,42M | 255k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (98%) | 3,59M | 1,82M | 2,97M | -1,15M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -442k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (106%) | 2,34M | 1,47M | 1,85M | -382k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (115%) | 2,25M | 1,24M | 3,94M | -2,70M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,40M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,08M). Melhor lucro seguro: Prison -3 (3,00M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | 7,08M | 3,50M | 513k | 2,99M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 6,02M | 2,87M | 517k | 2,35M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | 5,89M | 2,95M | 509k | 2,45M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 5,77M | 1,95M | 520k | 1,43M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (55%) | 7,17M | 2,86M | 1,33M | 1,54M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,60M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (59%) | 3,65M | 589k | 1,24M | -655k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -188k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (92%) | 6,51M | 3,98M | 2,08M | 1,90M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (109%) | 6,14M | 3,90M | 3,33M | 572k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (129%) | 6,07M | 3,23M | 4,58M | -1,35M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -867k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (127%) | 5,87M | 3,97M | 3,49M | 477k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 3: 571k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (131%) | 5,63M | 4,48M | 4,31M | 173k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 363k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (95%) | 4,76M | 2,78M | 2,39M | 386k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (92%) | 3,71M | 1,88M | 2,93M | -1,04M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -365k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (100%) | 2,41M | 1,52M | 1,81M | -287k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (109%) | 2,33M | 1,29M | 3,91M | -2,62M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,34M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (7,24M). Melhor lucro seguro: Winter Court (3,09M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 7,24M | 3,58M | 494k | 3,09M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (34%) | 6,16M | 2,94M | 502k | 2,43M | 4,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 5,96M | 2,01M | 505k | 1,50M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (32%) | 5,95M | 2,99M | 489k | 2,50M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (52%) | 7,31M | 2,92M | 1,26M | 1,66M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,72M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (56%) | 3,76M | 607k | 1,21M | -601k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -164k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (87%) | 6,67M | 4,08M | 2,02M | 2,05M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (104%) | 6,29M | 3,99M | 3,26M | 727k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (122%) | 6,20M | 3,30M | 4,50M | -1,19M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -793k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (121%) | 6,01M | 4,07M | 3,43M | 635k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 3: 725k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (124%) | 5,79M | 4,61M | 4,26M | 348k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 526k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (90%) | 4,89M | 2,85M | 2,34M | 507k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (87%) | 3,82M | 1,94M | 2,88M | -941k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -291k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (95%) | 2,49M | 1,57M | 1,77M | -204k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (103%) | 2,40M | 1,32M | 3,85M | -2,53M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,27M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Winter Court (7,33M). Melhor lucro seguro: Prison -3 (3,16M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 7,33M | 3,63M | 471k | 3,16M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (32%) | 6,28M | 2,99M | 495k | 2,50M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (32%) | 6,11M | 2,06M | 489k | 1,57M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 6,09M | 3,51M | 701k | 2,81M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (49%) | 7,43M | 2,97M | 1,18M | 1,79M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,84M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (53%) | 3,85M | 620k | 1,15M | -526k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -137k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (83%) | 6,81M | 4,16M | 1,95M | 2,21M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (98%) | 6,43M | 4,08M | 3,19M | 892k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (116%) | 6,36M | 3,39M | 4,42M | -1,03M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -697k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (115%) | 6,18M | 4,18M | 3,37M | 803k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 3: 889k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (118%) | 5,96M | 4,74M | 4,21M | 533k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 700k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (85%) | 5,02M | 2,92M | 2,29M | 637k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (83%) | 3,93M | 1,99M | 2,83M | -832k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -213k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (90%) | 2,56M | 1,61M | 1,72M | -106k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (98%) | 2,46M | 1,36M | 3,79M | -2,43M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,21M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 150: antes disso o monk típico não consegue matar os monstros: eles recebem 15% do dano físico.
- **Burster Spectre** (a partir do level 150): o monk típico não consegue matar os monstros: eles recebem 0% do dano físico.
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, armas e magias de monk (harmony, serene, virtues).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros, fórmulas das magias de monk, regras de harmony e serene.
- tibiamaps.io para os links.
