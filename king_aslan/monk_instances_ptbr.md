# Hunts instanciadas do King Aslan: monk (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um monk solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para monk e calibrado com hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o monk típico aguenta com segurança: 50: 464k (Ravenous Lava Lurker); 100: 1,86M (Ravenous Lava Lurker); 150: 1,92M (Hero Fortress); 200: 2,18M (Ravenous Lava Lurker); 250: 2,18M (Hero Fortress); 300: 2,60M (Were Lions); 400: 4,20M (Asura Mirror); 500: 5,37M (Winter Court); 600: 6,12M (Winter Court); 800: 6,78M (Winter Court); 1000: 7,87M (True Asura).
- **Perigo:** um monk tem mais ou menos dois terços da vida de um knight e luta colado. Instâncias que batem forte demais ficam **Difíceis** (a sua vida cai de 40% a 80% na pior rodada, com a cura contada) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O monk testado caçou a instância de Heroes mais ou menos nos levels 206 a 217, onde ela aparece como Segura (uns 16% no 200).
- **O bond elemental da arma decide muito.** Uma arma de monk transforma o seu dano no elemento do bond dela. Nas hunts de Heroes testadas, uma arma com bond de earth (sai of enlightenment) matou um terço mais devagar que uma física (pair of iron fists, 8,9k nos NPCs), porque Heroes recebem 50% de earth e 90% de físico. Os números usam bond físico; as Notas avisam quando os monstros de uma instância recebem bem mais earth ou energy, e lá esse bond serve melhor.
- **O macro que os números usam** (o macro helper do King Aslan, 5 slots de ataque):
  1. Spiritual Outburst (`exori gran mas nia`) com 1+ (a partir do level 300, magia da Roda do Destino), primeiro.
  2. Sweeping Takedown (`exori mas nia`) com 1+ (a partir do 60).
  3. Greater Flurry of Blows (`exori gran mas pug`) com 1+ (a partir do 90).
  4. Chained Penance (`exori med pug`) com 1+ (a partir do 70).
  5. Thousand Fist Blows (`exori mas amp pug`) com 1+ (a partir do 120). Abaixo do 120, o Flurry of Blows (`exori mas pug`) com 1+ ocupa o slot dele; abaixo do 70, Double Jab (`exori pug`) com 1+ e Greater Tiger Clash (`exori nia`) com 2+ ocupam os slots livres.
  - Stance: Virtue of Harmony (`utori virtu`): cada spender deixa 1 de harmony, então o próximo vem mais cedo.
  - Cura: `exura` com 95% de vida, `exura gran` com 85%, `exura gran tio` com 65%; great mana potion com 60% de mana, strong health potion com 50% de vida. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **Por que os spenders vêm primeiro:** spenders gastam toda a sua harmony (até 5 pontos, mais dano por ponto) e cortam o cooldown dos builders em 2 segundos por ponto, então eles nunca devem esperar atrás de um builder. Essa ordem e essa stance vêm de um vídeo-guia de monk de 2026; o monk testado no 293 matou 2.230 por hora com elas (2,50M de Raw XP), uns 15% acima da estimativa do macro antigo para esse level.
- **Sem imbuements nos números** (como nas hunts testadas). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 2,5 vezes mais devagar que o monk testado com a arma física no level ~213 a 217 (fist 88, o macro antigo) e 3,1 vezes mais devagar no 293 (fist 95, o macro acima), com o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia. O guia usa a média das duas, 2,75: kills, XP, loot e supplies por hora são 2,75 vezes os do modelo, até onde o respawn deixa, então os números ficam um pouco altos perto do 215 e baixos perto do 300; os supplies por kill caem para 82%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um monk típico: fist fighting na curva de skill dos guias públicos, magic level como o de um paladin, o equipamento de monk das estimativas públicas, a vida da Roda do Destino, a melhor arma de fist que um NPC vende abaixo do level 80 e um pair of iron fists (ataque 38, bond físico) a partir do 80, sem imbuements. O dano das magias usa as fórmulas de monk do Canary (o King Aslan roda em Canary): base power x fist fighting x ataque da arma mais level / 5, a harmony como o Canary conta, e o Thousand Fist Blows (que não está no Canary) pelo base power do TibiaWiki. Cada ponto de harmony ganho ou gasto cura um pouco; os números contam isso.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90: cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura gran tio`) uma vez por segundo; as potions não entram, então são margem extra. Onde um terço ou mais dos monstros te paralisam (asuras, furies e outros), o Perigo usa a pior puxada, mais um monstro chegando e nenhuma cura no meio: paralisado, você não consegue recuar nem sair dos beams. É uma parte da sua vida (meio box, como nas hunts testadas: melee inteiro de no máximo 5 monstros). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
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
- **Hero Fortress com pair of iron fists** (bond físico, ataque 38), o mesmo monk logo depois, level ~213 a 217, 15,8 minutos: 433 kills (Hero 180, Vicious Squire 153, Renegade Knight 60, Vile Grandmaster 36, Lich 4) = 1.648 por hora, **1,84M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 235k de supplies (143 por kill contra 234 com a sai) e 515k de cura por hora; loot de uns 775k por hora em preço de NPC. O modelo antes da calibração, no 215: 668 kills por hora e 163 gold de potions por kill. Esta hunt define o ponto do level 215 do ritmo e os supplies; as hunts com a sai conferem (os supplies por kill batem; o modelo lê o bond de earth um pouco mais leve do que as hunts mostraram).
- **Hero Fortress no level 293** (fist 95), 9 de dezembro, 12,9 minutos, com o macro acima (o Spiritual Outburst ainda não sai: ele precisa do 300) e Virtue of Harmony: 480 kills (Hero 199, Vicious Squire 164, Renegade Knight 69, Vile Grandmaster 43, Lich 5) = 2.230 por hora, **2,50M de Raw XP por hora**, 282k de supplies (126 por kill) e 454k de cura por hora; loot de uns 830k por hora em preço de NPC. O modelo antes da calibração, no 293: 727 kills por hora e 164 gold de potions por kill. Esta hunt define o ponto do level 300.
- Para comparar, na mesma instância: um knight level 235 fez 1,70M de Raw XP por hora (1,96M com Blood Rage), um sorcerer level 214 a 225 uns 1,9M, um paladin level 211 a 227 com diamond arrows uns 1,98M (os outros guias).

## Levels 50–100

Melhor XP segura: Ravenous Lava Lurker (464k). Melhor lucro seguro: Cyclop Edron (-9k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (40%) | 464k | 0 | 369k | -369k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (38%) | 243k | 74k | 84k | -10k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (50%) | 464k | 333k | 143k | 190k | 3,5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (503%) | 930k | 576k | 1,54M | -964k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -903k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (93%) | 489k | 258k | 535k | -277k | 3,1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (89%) | 426k | 218k | 238k | -20k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,86M). Melhor lucro seguro: Hero Fortress (451k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (22%) | 1,86M | 0 | 643k | -643k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -85k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (35%) | 1,58M | 834k | 383k | 451k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 751k | 539k | 131k | 408k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (13%) | 340k | 104k | 95k | 8k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (56%) | 719k | 368k | 155k | 213k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (72%) | 10k | 5k | 1,17M | -1,17M | 1,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; recebe 15% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (244%) | 2,68M | 1,66M | 1,17M | 490k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,92M). Melhor lucro seguro: Hero Fortress (662k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (25%) | 1,92M | 1,01M | 352k | 659k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (15%) | 1,91M | 0 | 520k | -520k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -37k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (24%) | 1,32M | 644k | 280k | 364k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | 816k | 586k | 149k | 437k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (37%) | 797k | 408k | 150k | 259k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (9%) | 386k | 118k | 98k | 20k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (85%) | 2,25M | 1,69M | 735k | 953k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (132%) | 1,54M | 833k | 1,23M | -401k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -380k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Ravenous Lava Lurker (2,18M). Melhor lucro seguro: Hero Fortress (811k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 2,18M | 0 | 474k | -474k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (16%) | 2,12M | 1,12M | 307k | 811k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | 1,45M | 708k | 249k | 459k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (27%) | 894k | 458k | 155k | 303k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (8%) | 892k | 641k | 163k | 478k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (6%) | 435k | 133k | 103k | 30k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 2,54M | 1,90M | 645k | 1,25M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (93%) | 1,78M | 960k | 1,10M | -138k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Hero Fortress (2,18M). Melhor lucro seguro: Iksupan (1,28M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | 2,18M | 1,15M | 280k | 868k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (19%) | 2,07M | 1,61M | 331k | 1,28M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (13%) | 1,47M | 718k | 225k | 493k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (22%) | 899k | 460k | 151k | 309k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (66%) | 3,64M | 1,81M | 968k | 838k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (61%) | 3,32M | 1,38M | 572k | 809k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (59%) | 2,62M | 1,57M | 864k | 703k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (47%) | 2,60M | 1,94M | 583k | 1,36M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (49%) | 2,27M | 765k | 861k | -97k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (74%) | 1,87M | 1,01M | 1,01M | -2k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (62%) | 1,84M | 1,19M | 618k | 577k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (57%) | 1,72M | 826k | 879k | -53k | 1,2 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (179%) | 4,99M | 1,99M | 2,86M | -869k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -732k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (83%) | 4,53M | 2,24M | 1,27M | 968k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (81%) | 3,76M | 2,29M | 1,18M | 1,11M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (83%) | 2,50M | 1,59M | 580k | 1,01M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (106%) | 2,21M | 1,12M | 1,93M | -816k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -564k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (99%) | 1,80M | 805k | 1,03M | -223k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (88%) | 316k | 158k | 1,46M | -1,30M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; recebe 35% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |

## Levels 300–350

Melhor XP segura: Were Lions (2,60M). Melhor lucro seguro: Were Lions (1,35M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (39%) | 2,60M | 1,94M | 591k | 1,35M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 2,18M | 1,15M | 295k | 856k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (15%) | 2,07M | 1,61M | 351k | 1,26M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (11%) | 1,47M | 718k | 249k | 470k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (18%) | 899k | 460k | 168k | 292k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (69%) | 4,54M | 2,25M | 1,25M | 1,00M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | 3,96M | 2,41M | 1,29M | 1,12M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,21M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (53%) | 3,76M | 1,57M | 609k | 959k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (55%) | 3,64M | 1,81M | 948k | 857k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (49%) | 2,61M | 1,56M | 879k | 686k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (57%) | 2,56M | 1,23M | 1,14M | 81k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (69%) | 2,50M | 1,59M | 594k | 999k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (41%) | 2,27M | 765k | 882k | -117k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (61%) | 1,86M | 1,00M | 991k | 11k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (52%) | 1,82M | 1,18M | 646k | 535k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (73%) | 304k | 150k | 1,46M | -1,31M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (149%) | 5,00M | 2,00M | 2,80M | -804k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -677k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (88%) | 2,21M | 1,12M | 1,92M | -804k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -547k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (82%) | 1,82M | 818k | 1,03M | -208k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

Melhor XP segura: Summer Court (3,20M). Melhor lucro seguro: Were Lions (1,46M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 3,20M | 1,59M | 812k | 776k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 2,82M | 1,17M | 521k | 653k | 1,8 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (33%) | 2,68M | 2,01M | 552k | 1,46M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (35%) | 2,57M | 1,54M | 789k | 750k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 2,39M | 807k | 840k | -34k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | 2,22M | 1,17M | 284k | 885k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (13%) | 2,10M | 1,63M | 338k | 1,30M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (40%) | 1,83M | 879k | 863k | 16k | 1,2 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (9%) | 1,47M | 718k | 249k | 470k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (58%) | 4,80M | 2,38M | 1,16M | 1,21M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (63%) | 4,12M | 2,51M | 1,18M | 1,33M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,41M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (73%) | 3,94M | 2,44M | 802k | 1,63M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (79%) | 2,85M | 1,28M | 1,41M | -132k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro com puxadas de até 2: -67k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (59%) | 2,50M | 1,59M | 553k | 1,04M | 1,7 | Fury 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (55%) | 2,42M | 1,58M | 690k | 885k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (75%) | 2,30M | 1,17M | 1,81M | -649k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -432k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (52%) | 1,97M | 1,06M | 915k | 146k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (62%) | 333k | 166k | 1,91M | -1,74M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,55M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (128%) | 5,22M | 2,08M | 2,69M | -608k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -506k/h |

## Levels 400–450

Melhor XP segura: Asura Mirror (4,20M). Melhor lucro seguro: Were Lions (1,68M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 4,20M | 1,75M | 562k | 1,19M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 4,01M | 1,99M | 851k | 1,14M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 3,02M | 1,82M | 893k | 927k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 1,82M | 1,24M | 821k | 423k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (51%) | 4,98M | 2,46M | 1,09M | 1,37M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (77%) | 4,64M | 2,75M | 1,29M | 1,46M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (58%) | 4,39M | 2,67M | 1,25M | 1,43M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,61M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (62%) | 4,33M | 2,06M | 1,14M | 918k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (59%) | 4,32M | 2,17M | 1,14M | 1,03M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (63%) | 4,24M | 2,63M | 785k | 1,84M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (76%) | 3,63M | 2,20M | 1,13M | 1,07M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (70%) | 3,28M | 2,02M | 1,41M | 613k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (57%) | 3,01M | 1,68M | 1,13M | 549k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (54%) | 2,55M | 1,47M | 969k | 498k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (46%) | 2,10M | 1,26M | 886k | 377k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (48%) | 1,63M | 1,07M | 888k | 182k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (94%) | 3,16M | 1,81M | 2,42M | -613k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 2: -541k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Summer Court (4,41M). Melhor lucro seguro: Were Lions (1,77M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 4,41M | 2,19M | 837k | 1,35M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 4,28M | 1,78M | 529k | 1,25M | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (33%) | 3,16M | 1,91M | 863k | 1,05M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 2,63M | 1,80M | 955k | 842k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (52%) | 5,66M | 2,80M | 1,24M | 1,56M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (68%) | 4,83M | 2,86M | 1,21M | 1,65M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (53%) | 4,59M | 2,31M | 1,14M | 1,17M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,19M/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (51%) | 4,55M | 2,77M | 1,15M | 1,62M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,79M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 4,46M | 2,13M | 1,06M | 1,07M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | 4,34M | 2,69M | 731k | 1,96M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (68%) | 3,77M | 2,28M | 1,04M | 1,23M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (62%) | 3,38M | 2,08M | 1,31M | 766k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (50%) | 3,14M | 1,75M | 1,05M | 701k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (48%) | 2,63M | 1,52M | 917k | 600k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (41%) | 2,17M | 1,31M | 849k | 458k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (42%) | 1,72M | 1,13M | 858k | 271k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (83%) | 3,31M | 1,89M | 2,33M | -445k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -240k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (5,37M). Melhor lucro seguro: Were Lions (1,83M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 5,37M | 2,66M | 924k | 1,73M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 4,79M | 2,00M | 521k | 1,47M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 4,71M | 2,34M | 813k | 1,53M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 4,43M | 2,70M | 881k | 1,82M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,00M | 2,01M | 832k | 1,17M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 3,47M | 2,10M | 835k | 1,26M | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 2,72M | 1,86M | 913k | 945k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (36%) | 2,27M | 1,37M | 821k | 549k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 2,25M | 1,25M | 786k | 467k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 1,76M | 1,15M | 818k | 336k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (61%) | 4,99M | 2,96M | 1,13M | 1,84M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (49%) | 4,62M | 2,20M | 974k | 1,23M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 4,39M | 2,72M | 683k | 2,03M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (61%) | 3,91M | 2,36M | 964k | 1,40M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (78%) | 3,55M | 2,03M | 2,38M | -351k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -116k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (56%) | 3,49M | 2,15M | 1,23M | 921k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (43%) | 2,80M | 1,61M | 891k | 720k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (5,57M). Melhor lucro seguro: Prison -3 (2,07M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 5,57M | 2,76M | 864k | 1,89M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (37%) | 4,88M | 2,03M | 489k | 1,54M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 4,84M | 2,95M | 909k | 2,04M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,07M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (33%) | 4,81M | 2,39M | 767k | 1,62M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 4,40M | 2,10M | 867k | 1,23M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (34%) | 4,14M | 2,08M | 798k | 1,28M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 3,68M | 2,22M | 800k | 1,42M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 3,41M | 2,33M | 997k | 1,33M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 2,90M | 1,67M | 859k | 808k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 2,35M | 1,42M | 793k | 623k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (36%) | 2,34M | 1,31M | 761k | 547k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 1,86M | 1,22M | 797k | 424k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (80%) | 6,07M | 2,43M | 2,34M | 86k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 4: 165k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (55%) | 5,13M | 3,05M | 1,04M | 2,01M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (56%) | 4,04M | 2,44M | 910k | 1,53M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (71%) | 3,71M | 2,12M | 2,31M | -184k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 5k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (50%) | 3,63M | 2,23M | 1,15M | 1,08M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (6,12M). Melhor lucro seguro: Were Hyenas (2,25M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (38%) | 6,12M | 3,03M | 946k | 2,08M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (39%) | 5,04M | 2,53M | 882k | 1,65M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (34%) | 4,97M | 2,07M | 464k | 1,61M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 4,95M | 3,01M | 909k | 2,10M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,17M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (30%) | 4,94M | 2,45M | 731k | 1,72M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 4,90M | 2,34M | 882k | 1,45M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 3,91M | 2,36M | 781k | 1,58M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 3,53M | 2,41M | 943k | 1,47M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 3,46M | 1,93M | 905k | 1,02M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 3,25M | 1,96M | 900k | 1,06M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 3,00M | 1,73M | 831k | 898k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (31%) | 1,91M | 1,25M | 766k | 486k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | 6,17M | 2,46M | 2,14M | 328k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (50%) | 5,29M | 3,14M | 955k | 2,18M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (61%) | 4,67M | 2,82M | 1,07M | 1,76M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (65%) | 3,83M | 2,19M | 2,21M | -17k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 125k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (46%) | 3,72M | 2,29M | 1,06M | 1,23M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (6,31M). Melhor lucro seguro: Were Hyenas (2,32M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (35%) | 6,31M | 3,12M | 877k | 2,25M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 5,26M | 2,64M | 870k | 1,77M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (28%) | 5,17M | 2,57M | 705k | 1,86M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 5,12M | 3,12M | 870k | 2,25M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,30M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,08M | 2,42M | 850k | 1,57M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (31%) | 5,07M | 2,11M | 437k | 1,68M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 4,09M | 2,28M | 942k | 1,34M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 4,06M | 2,45M | 757k | 1,70M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (33%) | 3,65M | 2,49M | 907k | 1,59M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (39%) | 3,61M | 2,17M | 879k | 1,29M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (32%) | 3,11M | 1,79M | 805k | 986k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 2,91M | 1,90M | 947k | 956k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (39%) | 2,85M | 1,76M | 760k | 996k | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (68%) | 6,40M | 2,56M | 2,14M | 419k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 494k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (46%) | 5,44M | 3,23M | 889k | 2,34M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (56%) | 4,82M | 2,91M | 988k | 1,93M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (59%) | 3,99M | 2,28M | 2,13M | 149k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 246k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Winter Court (6,45M). Melhor lucro seguro: Prison -3 (2,41M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (32%) | 6,45M | 3,19M | 838k | 2,36M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 5,44M | 2,59M | 867k | 1,73M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 5,41M | 2,71M | 838k | 1,88M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (38%) | 5,35M | 1,80M | 862k | 943k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (32%) | 5,27M | 3,21M | 839k | 2,37M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,41M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (29%) | 5,21M | 2,17M | 418k | 1,75M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 4,50M | 2,51M | 978k | 1,53M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 4,45M | 2,56M | 997k | 1,57M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (32%) | 4,19M | 2,53M | 735k | 1,79M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (39%) | 3,93M | 2,42M | 905k | 1,51M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 3,84M | 2,62M | 920k | 1,70M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 3,77M | 2,27M | 857k | 1,41M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 3,58M | 2,34M | 1,10M | 1,25M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (63%) | 6,57M | 2,62M | 2,05M | 570k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 643k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (43%) | 5,61M | 3,33M | 859k | 2,47M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (52%) | 4,97M | 3,00M | 919k | 2,08M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (55%) | 4,12M | 2,36M | 2,05M | 302k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 371k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (6,63M). Melhor lucro seguro: True Asura (2,56M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 6,63M | 3,28M | 802k | 2,48M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 5,71M | 3,39M | 822k | 2,56M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 5,56M | 2,65M | 831k | 1,82M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | 5,53M | 2,78M | 801k | 1,98M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 5,48M | 1,85M | 829k | 1,02M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | 5,39M | 3,28M | 803k | 2,48M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,53M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (23%) | 5,34M | 2,65M | 643k | 2,01M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 4,61M | 2,65M | 966k | 1,69M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (35%) | 4,59M | 2,56M | 909k | 1,65M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (30%) | 4,33M | 2,62M | 715k | 1,90M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (36%) | 4,08M | 2,51M | 863k | 1,65M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 3,92M | 2,67M | 882k | 1,79M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 3,88M | 2,34M | 830k | 1,51M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 3,86M | 2,53M | 1,15M | 1,38M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (40%) | 3,62M | 2,19M | 684k | 1,50M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (58%) | 6,67M | 2,66M | 1,86M | 804k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (51%) | 4,27M | 2,44M | 1,97M | 468k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 535k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (6,78M). Melhor lucro seguro: True Asura (2,70M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 6,78M | 3,35M | 764k | 2,59M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (37%) | 5,89M | 3,50M | 794k | 2,70M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (33%) | 5,72M | 2,73M | 803k | 1,92M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (30%) | 5,69M | 2,86M | 770k | 2,09M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (54%) | 6,87M | 2,74M | 1,85M | 892k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 964k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (59%) | 4,47M | 721k | 1,76M | -1,04M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -527k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (96%) | 6,43M | 3,93M | 2,85M | 1,08M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,13M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (116%) | 5,93M | 3,77M | 4,33M | -561k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -332k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (136%) | 5,80M | 3,92M | 4,61M | -695k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -247k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (138%) | 5,69M | 3,03M | 5,68M | -2,65M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,23M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (140%) | 5,41M | 4,30M | 5,50M | -1,20M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -489k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (99%) | 4,89M | 2,85M | 3,35M | -498k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -211k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (96%) | 4,46M | 2,26M | 3,64M | -1,38M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -638k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (105%) | 3,32M | 2,09M | 2,59M | -493k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (115%) | 2,81M | 1,55M | 4,77M | -3,22M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,91M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (6,91M). Melhor lucro seguro: True Asura (2,80M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (26%) | 6,91M | 3,42M | 732k | 2,69M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 6,01M | 3,56M | 763k | 2,80M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 6,00M | 3,46M | 1,22M | 2,23M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (31%) | 5,82M | 2,77M | 760k | 2,01M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (51%) | 6,92M | 2,77M | 1,65M | 1,11M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (55%) | 4,57M | 737k | 1,67M | -932k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -484k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (91%) | 6,62M | 4,05M | 2,77M | 1,28M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,31M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (109%) | 6,09M | 3,87M | 4,23M | -366k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -184k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (128%) | 5,98M | 4,04M | 4,54M | -496k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -68k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (130%) | 5,88M | 3,13M | 5,61M | -2,48M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,11M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (132%) | 5,59M | 4,44M | 5,43M | -990k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -342k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (93%) | 5,03M | 2,93M | 3,27M | -337k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -79k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (91%) | 4,58M | 2,32M | 3,54M | -1,22M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -518k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (99%) | 3,42M | 2,16M | 2,51M | -352k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (108%) | 2,90M | 1,60M | 4,69M | -3,09M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,82M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,25M). Melhor lucro seguro: True Asura (3,03M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (24%) | 7,25M | 3,59M | 733k | 2,85M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (33%) | 6,40M | 3,79M | 764k | 3,03M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (37%) | 6,30M | 3,63M | 1,20M | 2,43M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (29%) | 6,23M | 2,97M | 769k | 2,20M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (48%) | 7,43M | 2,97M | 1,73M | 1,24M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,31M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (52%) | 4,77M | 769k | 1,61M | -841k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -444k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (85%) | 6,92M | 4,23M | 2,73M | 1,50M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,53M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (103%) | 6,37M | 4,05M | 4,20M | -153k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -21k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (120%) | 6,23M | 4,21M | 4,49M | -280k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 126k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (122%) | 6,14M | 3,27M | 5,60M | -2,33M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -993k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (124%) | 5,83M | 4,64M | 5,39M | -746k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -179k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (88%) | 5,24M | 3,05M | 3,23M | -178k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 53k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (85%) | 4,77M | 2,42M | 3,50M | -1,08M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -404k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (93%) | 3,55M | 2,24M | 2,45M | -214k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (102%) | 3,01M | 1,66M | 4,63M | -2,98M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,72M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (7,53M). Melhor lucro seguro: True Asura (3,37M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | 7,53M | 3,73M | 713k | 3,01M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 7,01M | 4,16M | 786k | 3,37M | 3,7 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 6,44M | 3,71M | 1,12M | 2,58M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (27%) | 6,36M | 3,03M | 734k | 2,30M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | 7,58M | 3,03M | 1,64M | 1,39M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,46M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (49%) | 4,92M | 793k | 1,55M | -761k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -408k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (81%) | 7,10M | 4,34M | 2,66M | 1,68M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,71M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (97%) | 6,55M | 4,16M | 4,12M | 36k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 120k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (114%) | 6,41M | 4,33M | 4,42M | -84k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 299k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (116%) | 6,29M | 3,35M | 5,49M | -2,14M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -873k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (118%) | 5,99M | 4,76M | 5,30M | -532k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -39k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (83%) | 5,40M | 3,15M | 3,17M | -25k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 176k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (81%) | 4,91M | 2,49M | 3,43M | -936k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -293k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (88%) | 3,65M | 2,30M | 2,38M | -79k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (96%) | 3,10M | 1,71M | 4,56M | -2,85M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,63M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: True Asura (7,87M). Melhor lucro seguro: True Asura (3,83M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 7,87M | 4,67M | 835k | 3,83M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (22%) | 7,59M | 3,76M | 682k | 3,08M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (33%) | 6,63M | 3,82M | 1,06M | 2,76M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (26%) | 6,54M | 3,11M | 726k | 2,39M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (43%) | 7,73M | 3,09M | 1,54M | 1,54M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,61M/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (77%) | 7,27M | 4,45M | 2,57M | 1,87M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (79%) | 5,54M | 3,23M | 3,10M | 137k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 309k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (77%) | 5,05M | 2,56M | 3,34M | -780k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -171k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (47%) | 5,04M | 814k | 1,47M | -660k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -370k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (92%) | 6,70M | 4,25M | 4,02M | 233k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 2: 277k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (108%) | 6,60M | 4,46M | 4,35M | 116k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 479k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (110%) | 6,47M | 3,45M | 5,40M | -1,95M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -741k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (112%) | 6,17M | 4,91M | 5,22M | -316k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: 108k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (83%) | 3,78M | 2,38M | 2,33M | 59k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (91%) | 3,20M | 1,76M | 4,49M | -2,73M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,52M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 100: antes disso o monk típico não consegue matar os monstros: eles recebem 15% do dano físico.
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
