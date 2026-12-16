# Hunts instanciadas do King Aslan: monk (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um monk solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para monk e calibrado com hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o monk típico aguenta com segurança: 50: 369k (Ravenous Lava Lurker); 100: 1,65M (Ravenous Lava Lurker); 150: 1,82M (Hero Fortress); 200: 1,92M (Hero Fortress); 250: 2,21M (Iksupan); 300: 3,16M (Were Lions); 400: 4,83M (Asura Mirror); 500: 6,05M (Winter Court); 600: 6,83M (Winter Court); 800: 7,49M (Winter Court); 1000: 8,62M (True Asura).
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
- **Calibrado com hunts reais:** o guia separa cada kill em luta e andar + lootear. Em três hunts testadas com a arma física (instância de Heroes mais ou menos no 215 e no 293, Asura Mirror no 345), as lutas reais foram 2,1 vezes mais rápidas que as do modelo perto do level 220 e 3,35 vezes a partir do 300 (linha reta entre os dois, fixo fora disso: equipamento, Wheel e macros somam dano que o modelo não acompanha), e andar + lootear levou 0,9 segundo por kill (loot em área, instância privada cheia; o modelo conta uns 2,7). Então instâncias com lutas longas (monstros com muita vida) ganham menos que as lutas curtas dos Heroes. Kills, XP, loot e supplies por hora seguem isso, até onde o respawn deixa; as três hunts ficam a até 1% do guia. Os supplies por kill caem para 82%.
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

Melhor XP segura: Ravenous Lava Lurker (369k). Melhor lucro seguro: Cyclop Edron (-11k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (40%) | 369k | 0 | 293k | -293k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (38%) | 305k | 93k | 106k | -13k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (50%) | 515k | 370k | 159k | 211k | 3,5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (503%) | 749k | 463k | 1,24M | -775k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -724k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (89%) | 447k | 229k | 250k | -21k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (93%) | 400k | 211k | 438k | -227k | 3,1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,65M). Melhor lucro seguro: Stonerefiner (533k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (22%) | 1,65M | 0 | 572k | -572k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -66k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (35%) | 1,48M | 780k | 358k | 422k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 980k | 704k | 171k | 533k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (13%) | 489k | 149k | 137k | 12k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (56%) | 924k | 473k | 199k | 274k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (72%) | 7k | 4k | 891k | -887k | 1,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; recebe 15% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (244%) | 2,31M | 1,43M | 1,01M | 423k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,82M). Melhor lucro seguro: Hero Fortress (628k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (25%) | 1,82M | 960k | 334k | 626k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (15%) | 1,65M | 0 | 449k | -449k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -29k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (24%) | 1,41M | 687k | 299k | 388k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | 1,00M | 719k | 183k | 536k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (37%) | 945k | 484k | 177k | 307k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (9%) | 528k | 161k | 133k | 28k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (85%) | 2,04M | 1,53M | 665k | 862k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (132%) | 1,24M | 671k | 994k | -323k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -300k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Hero Fortress (1,92M). Melhor lucro seguro: Hero Fortress (735k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (16%) | 1,92M | 1,01M | 278k | 735k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 1,85M | 0 | 402k | -402k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | 1,47M | 716k | 252k | 464k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (8%) | 981k | 705k | 180k | 525k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (27%) | 967k | 495k | 168k | 327k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (6%) | 518k | 158k | 123k | 35k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 2,21M | 1,66M | 562k | 1,09M | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (93%) | 1,43M | 769k | 880k | -111k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Iksupan (2,21M). Melhor lucro seguro: Iksupan (1,37M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (19%) | 2,21M | 1,73M | 355k | 1,37M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | 2,21M | 1,16M | 284k | 879k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (13%) | 1,57M | 766k | 240k | 526k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (6%) | 1,08M | 773k | 197k | 576k | 3,3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (66%) | 3,57M | 1,77M | 951k | 823k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (61%) | 3,27M | 1,36M | 564k | 798k | 2,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (47%) | 2,63M | 1,97M | 591k | 1,38M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (59%) | 2,62M | 1,57M | 866k | 705k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (49%) | 2,17M | 732k | 824k | -92k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (74%) | 1,80M | 972k | 974k | -2k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (62%) | 1,80M | 1,17M | 605k | 566k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (57%) | 1,65M | 790k | 840k | -50k | 1,2 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (179%) | 4,62M | 1,85M | 2,65M | -805k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -679k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (83%) | 4,32M | 2,14M | 1,21M | 923k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (81%) | 3,61M | 2,20M | 1,14M | 1,06M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (83%) | 2,76M | 1,76M | 641k | 1,12M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (106%) | 2,15M | 1,09M | 1,89M | -797k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -542k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (99%) | 1,72M | 771k | 985k | -214k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (88%) | 297k | 148k | 1,37M | -1,22M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; recebe 35% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |

## Levels 300–350

Melhor XP segura: Were Lions (3,16M). Melhor lucro seguro: Were Lions (1,64M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (39%) | 3,16M | 2,36M | 719k | 1,64M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (15%) | 2,58M | 2,01M | 437k | 1,57M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 2,50M | 1,32M | 337k | 980k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (13%) | 1,75M | 755k | 272k | 483k | 4,1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro com puxadas de até 2: 515k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (5%) | 1,19M | 854k | 242k | 611k | 3,3 | Stonerefiner 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (69%) | 5,31M | 2,63M | 1,46M | 1,17M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | 4,71M | 2,86M | 1,53M | 1,33M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,43M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (53%) | 4,50M | 1,87M | 729k | 1,15M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (55%) | 4,43M | 2,20M | 1,15M | 1,04M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (69%) | 3,39M | 2,17M | 807k | 1,36M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (49%) | 3,27M | 1,96M | 1,10M | 858k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (57%) | 3,13M | 1,50M | 1,40M | 99k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (41%) | 2,77M | 935k | 1,08M | -143k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (61%) | 2,26M | 1,22M | 1,21M | 13k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (52%) | 2,24M | 1,46M | 798k | 661k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (73%) | 371k | 183k | 1,78M | -1,60M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (149%) | 5,67M | 2,26M | 3,17M | -912k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -777k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (88%) | 2,72M | 1,38M | 2,37M | -992k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -672k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (82%) | 2,24M | 1,00M | 1,26M | -255k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

Melhor XP segura: Summer Court (3,89M). Melhor lucro seguro: Were Lions (1,77M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 3,89M | 1,93M | 988k | 944k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 3,38M | 1,41M | 626k | 784k | 1,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (33%) | 3,26M | 2,44M | 671k | 1,77M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (35%) | 3,21M | 1,93M | 987k | 938k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 2,93M | 987k | 1,03M | -41k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (13%) | 2,61M | 2,03M | 420k | 1,61M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | 2,54M | 1,34M | 325k | 1,01M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (40%) | 2,24M | 1,08M | 1,06M | 20k | 1,2 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (11%) | 1,76M | 760k | 259k | 501k | 4,1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (58%) | 5,60M | 2,77M | 1,36M | 1,41M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (63%) | 4,89M | 2,98M | 1,40M | 1,58M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,67M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (73%) | 4,31M | 2,67M | 880k | 1,79M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (79%) | 3,52M | 1,58M | 1,74M | -162k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro com puxadas de até 2: -83k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (59%) | 3,39M | 2,17M | 752k | 1,41M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (55%) | 3,01M | 1,95M | 856k | 1,10M | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (75%) | 2,84M | 1,44M | 2,24M | -802k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -531k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (52%) | 2,39M | 1,29M | 1,11M | 178k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (62%) | 406k | 202k | 2,33M | -2,13M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,89M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (128%) | 5,90M | 2,36M | 3,04M | -687k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -579k/h |

## Levels 400–450

Melhor XP segura: Asura Mirror (4,83M). Melhor lucro seguro: Were Lions (1,97M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 4,83M | 2,01M | 647k | 1,36M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 4,71M | 2,34M | 999k | 1,34M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 3,68M | 2,23M | 1,09M | 1,13M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 2,20M | 1,50M | 990k | 510k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (51%) | 5,64M | 2,79M | 1,24M | 1,55M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (77%) | 5,41M | 3,21M | 1,51M | 1,70M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (62%) | 5,08M | 2,42M | 1,34M | 1,08M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (58%) | 5,07M | 3,08M | 1,44M | 1,65M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,86M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (59%) | 5,02M | 2,52M | 1,33M | 1,20M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (63%) | 4,50M | 2,78M | 832k | 1,95M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (76%) | 4,28M | 2,59M | 1,32M | 1,26M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (70%) | 3,93M | 2,42M | 1,68M | 734k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (57%) | 3,62M | 2,02M | 1,36M | 660k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (54%) | 3,09M | 1,78M | 1,17M | 603k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (46%) | 2,56M | 1,54M | 1,08M | 460k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (48%) | 1,96M | 1,29M | 1,07M | 219k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (94%) | 3,79M | 2,17M | 2,90M | -735k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 2: -650k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Summer Court (5,15M). Melhor lucro seguro: Were Lions (2,07M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (40%) | 5,15M | 2,56M | 979k | 1,58M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 4,92M | 2,05M | 608k | 1,44M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (33%) | 3,86M | 2,33M | 1,05M | 1,28M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (40%) | 3,16M | 2,16M | 1,15M | 1,01M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (52%) | 6,36M | 3,15M | 1,40M | 1,75M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,77M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (68%) | 5,62M | 3,33M | 1,41M | 1,92M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (53%) | 5,32M | 2,67M | 1,32M | 1,35M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,38M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 5,24M | 2,50M | 1,24M | 1,26M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (51%) | 5,24M | 3,19M | 1,33M | 1,86M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,06M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | 4,59M | 2,84M | 773k | 2,07M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (68%) | 4,43M | 2,68M | 1,23M | 1,45M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (62%) | 4,04M | 2,49M | 1,57M | 916k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (50%) | 3,77M | 2,11M | 1,26M | 841k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (48%) | 3,19M | 1,84M | 1,11M | 726k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (41%) | 2,65M | 1,60M | 1,04M | 559k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (42%) | 2,07M | 1,36M | 1,03M | 325k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (83%) | 3,96M | 2,26M | 2,80M | -533k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -289k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (6,05M). Melhor lucro seguro: Were Lions (2,13M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 6,05M | 3,00M | 1,04M | 1,95M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 5,49M | 2,73M | 948k | 1,78M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 5,47M | 2,28M | 595k | 1,68M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 5,11M | 3,11M | 1,02M | 2,10M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,66M | 2,34M | 970k | 1,37M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 4,24M | 2,56M | 1,02M | 1,54M | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 3,27M | 2,23M | 1,10M | 1,13M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (36%) | 2,77M | 1,67M | 1,00M | 670k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 2,71M | 1,51M | 947k | 563k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 2,12M | 1,39M | 982k | 404k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (61%) | 5,81M | 3,44M | 1,31M | 2,13M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (49%) | 5,42M | 2,58M | 1,14M | 1,44M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | 4,63M | 2,87M | 721k | 2,15M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (61%) | 4,59M | 2,77M | 1,13M | 1,64M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (78%) | 4,25M | 2,43M | 2,85M | -420k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -140k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (56%) | 4,17M | 2,57M | 1,47M | 1,10M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (43%) | 3,39M | 1,95M | 1,08M | 871k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (6,26M). Melhor lucro seguro: Prison -3 (2,38M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 6,26M | 3,10M | 972k | 2,13M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (40%) | 5,71M | 1,92M | 1,14M | 781k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (33%) | 5,60M | 2,78M | 894k | 1,89M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (37%) | 5,56M | 2,32M | 558k | 1,76M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,17M | 2,46M | 1,02M | 1,44M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (34%) | 4,82M | 2,42M | 928k | 1,49M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | 4,51M | 2,72M | 979k | 1,74M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 4,09M | 2,79M | 1,19M | 1,59M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 3,50M | 2,02M | 1,04M | 978k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 2,87M | 1,73M | 968k | 761k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (36%) | 2,82M | 1,58M | 916k | 659k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 2,23M | 1,46M | 955k | 508k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (80%) | 6,68M | 2,67M | 2,57M | 95k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 4: 182k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (55%) | 5,96M | 3,54M | 1,20M | 2,33M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (56%) | 4,74M | 2,86M | 1,07M | 1,80M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (71%) | 4,44M | 2,54M | 2,76M | -220k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 6k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (50%) | 4,33M | 2,67M | 1,37M | 1,29M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (6,83M). Melhor lucro seguro: Prison -3 (2,49M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (38%) | 6,83M | 3,38M | 1,06M | 2,33M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 5,88M | 1,98M | 1,09M | 892k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (39%) | 5,81M | 2,92M | 1,02M | 1,90M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (30%) | 5,75M | 2,85M | 851k | 2,00M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 5,73M | 2,73M | 1,03M | 1,70M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | 5,67M | 3,45M | 1,04M | 2,41M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,49M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 4,79M | 2,89M | 955k | 1,94M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 4,22M | 2,88M | 1,13M | 1,75M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 4,14M | 2,31M | 1,08M | 1,23M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 3,97M | 2,39M | 1,10M | 1,29M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 3,63M | 2,09M | 1,01M | 1,09M | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (31%) | 2,29M | 1,50M | 918k | 582k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (73%) | 6,77M | 2,70M | 2,34M | 360k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (50%) | 6,13M | 3,64M | 1,11M | 2,53M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (61%) | 5,44M | 3,29M | 1,24M | 2,05M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (65%) | 4,58M | 2,62M | 2,64M | -21k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 150k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (46%) | 4,45M | 2,73M | 1,27M | 1,47M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (7,02M). Melhor lucro seguro: Prison -3 (2,63M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (35%) | 7,02M | 3,48M | 976k | 2,50M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 6,05M | 3,04M | 1,00M | 2,03M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (33%) | 6,02M | 2,03M | 1,05M | 985k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (28%) | 6,01M | 2,98M | 818k | 2,16M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 5,93M | 2,82M | 993k | 1,83M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | 5,86M | 3,57M | 996k | 2,57M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,63M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | 4,97M | 3,00M | 926k | 2,08M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 4,89M | 2,73M | 1,12M | 1,60M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (39%) | 4,41M | 2,66M | 1,08M | 1,58M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (33%) | 4,37M | 2,98M | 1,08M | 1,90M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (32%) | 3,76M | 2,17M | 974k | 1,19M | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 3,45M | 2,26M | 1,13M | 1,14M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (39%) | 3,43M | 2,11M | 912k | 1,19M | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (68%) | 7,00M | 2,79M | 2,34M | 459k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 541k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (46%) | 6,30M | 3,74M | 1,03M | 2,71M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (56%) | 5,61M | 3,39M | 1,15M | 2,24M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (59%) | 4,77M | 2,72M | 2,54M | 178k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 296k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Winter Court (7,16M). Melhor lucro seguro: Prison -3 (2,75M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (32%) | 7,16M | 3,55M | 931k | 2,62M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (38%) | 6,38M | 2,15M | 1,03M | 1,12M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 6,34M | 3,02M | 1,01M | 2,01M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 6,21M | 3,12M | 963k | 2,15M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (25%) | 6,03M | 2,99M | 779k | 2,21M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (32%) | 6,02M | 3,67M | 958k | 2,71M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,75M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 5,37M | 3,00M | 1,17M | 1,83M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 5,37M | 3,09M | 1,20M | 1,89M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (32%) | 5,13M | 3,10M | 899k | 2,20M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (39%) | 4,69M | 2,89M | 1,08M | 1,81M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 4,61M | 2,78M | 1,05M | 1,73M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 4,58M | 3,13M | 1,10M | 2,03M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 4,23M | 2,77M | 1,30M | 1,48M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (63%) | 7,16M | 2,86M | 2,24M | 622k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 702k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (43%) | 6,49M | 3,85M | 993k | 2,86M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (52%) | 5,78M | 3,49M | 1,07M | 2,42M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (55%) | 4,92M | 2,81M | 2,45M | 361k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 443k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (7,35M). Melhor lucro seguro: True Asura (2,96M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | 7,35M | 3,64M | 888k | 2,75M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 6,59M | 3,91M | 949k | 2,96M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 6,53M | 2,20M | 988k | 1,21M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 6,46M | 3,08M | 967k | 2,11M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | 6,35M | 3,19M | 919k | 2,27M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (23%) | 6,20M | 3,08M | 745k | 2,33M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | 6,15M | 3,74M | 916k | 2,83M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,89M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 5,56M | 3,20M | 1,17M | 2,03M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (35%) | 5,47M | 3,05M | 1,08M | 1,97M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (30%) | 5,30M | 3,20M | 875k | 2,33M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (36%) | 4,87M | 3,00M | 1,03M | 1,97M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 4,75M | 2,86M | 1,02M | 1,85M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (36%) | 4,68M | 3,19M | 1,05M | 2,14M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 4,56M | 2,98M | 1,36M | 1,62M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 1,64M/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (40%) | 4,26M | 2,58M | 805k | 1,77M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (58%) | 7,26M | 2,90M | 2,03M | 876k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (51%) | 5,09M | 2,91M | 2,35M | 558k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 3: 638k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (7,49M). Melhor lucro seguro: True Asura (3,12M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 7,49M | 3,71M | 845k | 2,86M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (37%) | 6,80M | 4,03M | 916k | 3,12M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (33%) | 6,75M | 2,28M | 952k | 1,32M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 6,68M | 3,85M | 1,38M | 2,46M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (54%) | 7,46M | 2,98M | 2,01M | 969k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,05M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (59%) | 5,43M | 875k | 2,14M | -1,26M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -640k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (96%) | 7,55M | 4,62M | 3,34M | 1,27M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,33M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (116%) | 6,99M | 4,44M | 5,10M | -661k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -395k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (136%) | 6,94M | 4,69M | 5,52M | -832k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -296k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (138%) | 6,82M | 3,64M | 6,82M | -3,18M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,49M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (140%) | 6,46M | 5,14M | 6,58M | -1,44M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -589k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (99%) | 5,80M | 3,38M | 3,97M | -591k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -252k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (96%) | 5,38M | 2,73M | 4,40M | -1,67M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -773k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (105%) | 4,02M | 2,53M | 3,13M | -597k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (115%) | 3,40M | 1,87M | 5,78M | -3,90M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,32M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (7,63M). Melhor lucro seguro: True Asura (3,22M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (26%) | 7,63M | 3,78M | 808k | 2,97M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 7,21M | 4,15M | 1,47M | 2,68M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 6,92M | 4,10M | 879k | 3,22M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (30%) | 6,88M | 2,32M | 917k | 1,40M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (51%) | 7,51M | 3,00M | 1,79M | 1,21M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (55%) | 5,55M | 895k | 2,03M | -1,13M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -589k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (91%) | 7,76M | 4,75M | 3,25M | 1,50M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,54M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (109%) | 7,17M | 4,55M | 4,98M | -430k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -219k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (128%) | 7,15M | 4,84M | 5,43M | -593k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -82k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (130%) | 7,05M | 3,76M | 6,72M | -2,97M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,34M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (132%) | 6,67M | 5,31M | 6,49M | -1,18M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -412k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (93%) | 5,96M | 3,47M | 3,87M | -399k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -94k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (91%) | 5,52M | 2,80M | 4,27M | -1,47M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -627k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (99%) | 4,14M | 2,61M | 3,04M | -425k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (108%) | 3,51M | 1,93M | 5,68M | -3,74M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,20M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,81M). Melhor lucro seguro: True Asura (3,38M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (24%) | 7,81M | 3,87M | 790k | 3,08M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (37%) | 7,47M | 4,30M | 1,42M | 2,88M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (33%) | 7,14M | 4,23M | 853k | 3,38M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (29%) | 7,03M | 3,35M | 868k | 2,48M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (48%) | 7,84M | 3,13M | 1,82M | 1,31M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,38M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (52%) | 5,74M | 925k | 1,94M | -1,01M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -537k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (85%) | 7,98M | 4,88M | 3,15M | 1,73M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,77M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (103%) | 7,38M | 4,69M | 4,86M | -177k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -25k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (120%) | 7,38M | 4,99M | 5,32M | -331k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 150k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (122%) | 7,30M | 3,89M | 6,66M | -2,77M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,19M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (124%) | 6,89M | 5,48M | 6,36M | -881k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -214k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (88%) | 6,16M | 3,59M | 3,80M | -210k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 63k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (85%) | 5,70M | 2,89M | 4,18M | -1,29M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -486k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (93%) | 4,27M | 2,69M | 2,95M | -257k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (102%) | 3,63M | 2,00M | 5,58M | -3,59M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,08M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (8,07M). Melhor lucro seguro: True Asura (3,73M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | 8,07M | 4,00M | 765k | 3,23M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 7,77M | 4,61M | 871k | 3,73M | 3,7 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 7,63M | 4,39M | 1,33M | 3,06M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (27%) | 7,17M | 2,42M | 860k | 1,56M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | 7,98M | 3,19M | 1,72M | 1,46M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,54M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (49%) | 5,92M | 955k | 1,87M | -916k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -492k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (81%) | 8,18M | 5,00M | 3,06M | 1,94M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,97M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (114%) | 7,58M | 5,12M | 5,22M | -100k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 355k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (97%) | 7,58M | 4,81M | 4,77M | 41k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 141k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (116%) | 7,46M | 3,98M | 6,51M | -2,54M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,05M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (118%) | 7,07M | 5,63M | 6,25M | -629k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -47k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (83%) | 6,34M | 3,70M | 3,73M | -29k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 209k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (81%) | 5,86M | 2,97M | 4,09M | -1,12M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -352k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (88%) | 4,38M | 2,77M | 2,86M | -95k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (96%) | 3,73M | 2,06M | 5,49M | -3,44M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,97M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: True Asura (8,62M). Melhor lucro seguro: True Asura (4,20M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 8,62M | 5,11M | 915k | 4,20M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (22%) | 8,14M | 4,03M | 731k | 3,30M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (33%) | 7,85M | 4,52M | 1,25M | 3,27M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (25%) | 7,36M | 2,48M | 835k | 1,64M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (77%) | 8,37M | 5,12M | 2,96M | 2,16M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 2,18M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (43%) | 8,12M | 3,24M | 1,62M | 1,62M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,70M/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (79%) | 6,51M | 3,79M | 3,63M | 160k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 366k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (47%) | 6,07M | 979k | 1,77M | -794k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -447k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (77%) | 6,03M | 3,06M | 3,99M | -931k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -206k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (108%) | 7,80M | 5,28M | 5,14M | 137k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 569k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (92%) | 7,74M | 4,92M | 4,65M | 269k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 2: 322k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (110%) | 7,67M | 4,09M | 6,40M | -2,31M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -889k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (112%) | 7,28M | 5,79M | 6,16M | -373k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: 129k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (83%) | 4,54M | 2,87M | 2,80M | 71k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (91%) | 3,86M | 2,12M | 5,41M | -3,29M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -1,84M/h |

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
