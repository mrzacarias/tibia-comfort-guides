# Hunts instanciadas do King Aslan: monk (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um monk solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../README.md), adaptado para monk e calibrado com hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o monk típico aguenta com segurança: 50: 369k (Ravenous Lava Lurker); 100: 1,65M (Ravenous Lava Lurker); 150: 1,82M (Hero Fortress); 200: 1,92M (Hero Fortress); 250: 2,21M (Iksupan); 300: 2,58M (Iksupan); 400: 4,10M (Summer Court); 500: 5,97M (Winter Court); 600: 6,83M (Winter Court); 800: 7,49M (Winter Court); 1000: 8,14M (Winter Court).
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

Melhor XP segura: Ravenous Lava Lurker (369k). Melhor lucro seguro: Cyclop Edron (-16k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (40%) | 369k | 0 | 297k | -297k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (38%) | 301k | 92k | 108k | -16k | 3,1 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (54%) | 515k | 370k | 168k | 203k | 3,5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (505%) | 749k | 463k | 1,25M | -786k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -734k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Mortal (92%) | 447k | 229k | 256k | -27k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (96%) | 400k | 211k | 447k | -236k | 3,1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,65M). Melhor lucro seguro: Stonerefiner (533k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (24%) | 1,65M | 0 | 594k | -594k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -79k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (37%) | 1,35M | 714k | 370k | 344k | 3,1 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (19%) | 980k | 704k | 171k | 533k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (16%) | 489k | 149k | 137k | 12k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (64%) | 924k | 473k | 208k | 265k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (73%) | 7k | 4k | 908k | -904k | 1,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; recebe 15% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (252%) | 2,31M | 1,43M | 1,04M | 388k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

## Levels 150–200

Melhor XP segura: Hero Fortress (1,82M). Melhor lucro seguro: Hero Fortress (612k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (30%) | 1,82M | 960k | 350k | 610k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (15%) | 1,65M | 0 | 460k | -460k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -36k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (27%) | 1,41M | 687k | 306k | 381k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (12%) | 1,00M | 719k | 183k | 536k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (38%) | 920k | 471k | 183k | 289k | 3,3 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (10%) | 528k | 161k | 133k | 28k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Mortal (88%) | 2,04M | 1,53M | 684k | 843k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (137%) | 1,24M | 671k | 1,02M | -352k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -319k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Hero Fortress (1,92M). Melhor lucro seguro: Hero Fortress (720k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (20%) | 1,92M | 1,01M | 293k | 720k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 1,85M | 0 | 414k | -414k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -7k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (18%) | 1,47M | 716k | 258k | 458k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | 981k | 705k | 180k | 525k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (31%) | 967k | 495k | 168k | 327k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (8%) | 518k | 158k | 123k | 35k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (64%) | 2,21M | 1,66M | 585k | 1,07M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (101%) | 1,43M | 769k | 931k | -162k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Iksupan (2,21M). Melhor lucro seguro: Iksupan (1,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (22%) | 2,21M | 1,73M | 367k | 1,36M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (15%) | 2,21M | 1,16M | 297k | 866k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (14%) | 1,57M | 766k | 241k | 524k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (7%) | 1,08M | 773k | 197k | 576k | 3,3 | Stonerefiner 100% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (70%) | 3,57M | 1,77M | 1,00M | 770k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (65%) | 3,27M | 1,36M | 583k | 779k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (50%) | 2,63M | 1,97M | 615k | 1,36M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (53%) | 2,48M | 1,48M | 855k | 630k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (51%) | 2,17M | 732k | 841k | -109k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (80%) | 1,80M | 972k | 1,04M | -64k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (66%) | 1,80M | 1,17M | 624k | 546k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (59%) | 1,65M | 790k | 853k | -63k | 1,2 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (187%) | 4,62M | 1,85M | 2,79M | -942k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -795k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (86%) | 4,32M | 2,14M | 1,27M | 867k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (85%) | 3,61M | 2,20M | 1,19M | 1,01M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (87%) | 2,76M | 1,76M | 662k | 1,10M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (108%) | 2,15M | 1,09M | 1,94M | -854k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -576k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (105%) | 1,72M | 771k | 1,03M | -261k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (91%) | 297k | 148k | 1,42M | -1,27M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 21%; recebe 35% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |

## Levels 300–350

Melhor XP segura: Iksupan (2,58M). Melhor lucro seguro: Iksupan (1,56M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (18%) | 2,58M | 2,01M | 448k | 1,56M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | 2,50M | 1,32M | 348k | 970k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (13%) | 1,74M | 768k | 266k | 502k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (6%) | 1,19M | 854k | 242k | 611k | 3,3 | Stonerefiner 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (71%) | 5,31M | 2,63M | 1,53M | 1,10M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (77%) | 4,71M | 2,86M | 1,60M | 1,26M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,37M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (56%) | 4,50M | 1,87M | 754k | 1,12M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (58%) | 4,43M | 2,20M | 1,22M | 976k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (73%) | 3,39M | 2,17M | 831k | 1,33M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (52%) | 3,27M | 1,96M | 1,14M | 817k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (41%) | 3,16M | 2,36M | 746k | 1,62M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (42%) | 2,77M | 935k | 1,10M | -163k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (66%) | 2,26M | 1,22M | 1,28M | -64k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (55%) | 2,24M | 1,46M | 819k | 639k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (48%) | 2,13M | 1,02M | 1,12M | -101k | 1,2 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (75%) | 371k | 183k | 1,85M | -1,67M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 41%, Ripper Spectre 26%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (156%) | 5,67M | 2,26M | 3,34M | -1,08M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -917k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (97%) | 3,36M | 1,51M | 1,95M | -444k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -317k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (90%) | 2,72M | 1,38M | 2,44M | -1,06M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -716k/h |

## Levels 350–400

Melhor XP segura: Asura Mirror (3,38M). Melhor lucro seguro: Were Lions (1,75M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 3,38M | 1,41M | 638k | 772k | 1,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (35%) | 3,26M | 2,44M | 695k | 1,75M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (37%) | 3,21M | 1,93M | 1,02M | 904k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 2,93M | 987k | 1,05M | -60k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (15%) | 2,61M | 2,03M | 427k | 1,61M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 2,54M | 1,34M | 327k | 1,01M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (12%) | 1,76M | 774k | 252k | 521k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (61%) | 5,60M | 2,77M | 1,43M | 1,35M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (66%) | 4,89M | 2,98M | 1,47M | 1,51M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,61M/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (49%) | 4,59M | 2,28M | 1,10M | 1,18M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (75%) | 4,31M | 2,67M | 919k | 1,75M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (62%) | 3,39M | 2,17M | 773k | 1,39M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (50%) | 3,27M | 1,57M | 1,32M | 250k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (76%) | 2,84M | 1,44M | 2,31M | -873k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico, mas 80% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -574k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (48%) | 2,41M | 1,57M | 783k | 784k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (56%) | 2,39M | 1,29M | 1,19M | 102k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; recebe 64% do dano físico, mas 90% de earth: uma arma com bond de earth serve melhor |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (64%) | 406k | 202k | 2,43M | -2,23M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 34% do dano físico, mas 96% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,98M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (133%) | 5,90M | 2,36M | 3,21M | -849k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -717k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (83%) | 3,52M | 1,58M | 1,83M | -257k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro com puxadas de até 2: -164k/h |

## Levels 400–450

Melhor XP segura: Summer Court (4,10M). Melhor lucro seguro: Were Lions (1,91M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 4,10M | 2,04M | 978k | 1,06M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 3,68M | 2,23M | 1,12M | 1,11M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (53%) | 5,64M | 2,79M | 1,31M | 1,49M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (79%) | 5,41M | 3,21M | 1,57M | 1,64M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (60%) | 5,07M | 3,08M | 1,51M | 1,58M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,80M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (62%) | 4,77M | 2,40M | 1,31M | 1,08M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | 4,69M | 2,24M | 1,26M | 980k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (65%) | 4,50M | 2,78M | 858k | 1,93M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (73%) | 3,93M | 2,42M | 1,78M | 637k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (55%) | 3,74M | 2,39M | 753k | 1,64M | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Fury 100% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (60%) | 3,62M | 2,02M | 1,42M | 595k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (57%) | 3,09M | 1,78M | 1,23M | 546k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (49%) | 3,04M | 2,07M | 1,24M | 833k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (45%) | 2,56M | 1,54M | 1,08M | 459k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (50%) | 1,96M | 1,29M | 1,09M | 199k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (81%) | 4,28M | 2,59M | 1,42M | 1,17M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (100%) | 3,79M | 2,17M | 3,11M | -940k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro com puxadas de até 2: -827k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Asura Mirror (4,92M). Melhor lucro seguro: Were Lions (2,04M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 4,92M | 2,05M | 628k | 1,42M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (37%) | 4,87M | 2,42M | 975k | 1,44M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (34%) | 3,86M | 2,33M | 1,08M | 1,25M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 2,65M | 1,60M | 1,04M | 558k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (37%) | 2,30M | 1,57M | 980k | 588k | 1,6 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (54%) | 6,36M | 3,15M | 1,46M | 1,68M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,71M/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (70%) | 5,62M | 3,33M | 1,47M | 1,86M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (57%) | 5,32M | 2,67M | 1,43M | 1,24M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,28M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (58%) | 5,24M | 2,50M | 1,32M | 1,17M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (53%) | 5,24M | 3,19M | 1,39M | 1,80M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,01M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (58%) | 4,59M | 2,84M | 798k | 2,04M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (72%) | 4,43M | 2,68M | 1,32M | 1,36M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (65%) | 4,04M | 2,49M | 1,67M | 821k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (53%) | 3,77M | 2,11M | 1,33M | 776k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (50%) | 3,19M | 1,84M | 1,14M | 697k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (44%) | 2,07M | 1,36M | 1,05M | 307k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (89%) | 3,96M | 2,26M | 3,00M | -737k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -418k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (5,97M). Melhor lucro seguro: Were Lions (2,11M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 5,97M | 2,96M | 1,07M | 1,88M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 5,49M | 2,73M | 984k | 1,74M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 5,34M | 2,23M | 598k | 1,63M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 4,51M | 1,52M | 1,10M | 418k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 4,24M | 2,56M | 1,05M | 1,52M | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 3,27M | 2,23M | 1,13M | 1,10M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | 2,77M | 1,67M | 1,00M | 670k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 2,12M | 1,39M | 999k | 387k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (63%) | 5,81M | 3,44M | 1,37M | 2,07M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (51%) | 5,49M | 2,75M | 1,32M | 1,43M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor; mais lucro com puxadas de até 4: 1,47M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (52%) | 5,42M | 2,58M | 1,23M | 1,36M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (52%) | 4,63M | 2,87M | 743k | 2,12M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (65%) | 4,59M | 2,77M | 1,22M | 1,55M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (58%) | 4,17M | 2,57M | 1,56M | 1,01M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (80%) | 4,13M | 2,36M | 2,89M | -532k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -268k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (47%) | 3,89M | 2,17M | 1,22M | 950k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (45%) | 3,39M | 1,95M | 1,11M | 843k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (6,26M). Melhor lucro seguro: Prison -3 (2,35M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (37%) | 6,26M | 3,10M | 1,01M | 2,09M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (35%) | 5,60M | 2,78M | 927k | 1,85M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 5,56M | 2,32M | 578k | 1,74M | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 5,55M | 3,38M | 1,03M | 2,35M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 5,17M | 2,46M | 1,05M | 1,41M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 4,82M | 2,42M | 968k | 1,45M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (31%) | 4,74M | 1,60M | 1,06M | 535k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (38%) | 4,51M | 2,72M | 1,00M | 1,72M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 3,82M | 2,30M | 1,14M | 1,17M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 3,50M | 2,02M | 1,07M | 952k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (35%) | 3,35M | 2,29M | 1,09M | 1,20M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 2,82M | 1,58M | 937k | 639k | 1,4 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (35%) | 2,23M | 1,46M | 972k | 492k | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (57%) | 5,96M | 3,54M | 1,26M | 2,27M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (59%) | 4,74M | 2,86M | 1,12M | 1,74M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (76%) | 4,44M | 2,54M | 2,97M | -434k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -122k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (53%) | 4,33M | 2,67M | 1,47M | 1,20M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (6,83M). Melhor lucro seguro: Prison -3 (2,46M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 6,83M | 3,38M | 1,12M | 2,26M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (38%) | 5,88M | 1,98M | 1,12M | 864k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (32%) | 5,75M | 2,85M | 882k | 1,97M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (39%) | 5,67M | 3,45M | 1,07M | 2,38M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,46M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 5,40M | 2,71M | 979k | 1,73M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 5,31M | 2,53M | 1,01M | 1,52M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | 4,79M | 2,89M | 980k | 1,91M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 4,22M | 2,88M | 1,19M | 1,69M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 4,20M | 2,53M | 1,11M | 1,42M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 4,14M | 2,31M | 1,11M | 1,20M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (37%) | 3,63M | 2,09M | 1,03M | 1,06M | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (40%) | 3,37M | 2,21M | 1,21M | 992k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (77%) | 6,77M | 2,70M | 2,49M | 213k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (52%) | 6,13M | 3,64M | 1,17M | 2,47M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (64%) | 5,44M | 3,29M | 1,35M | 1,94M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (69%) | 4,58M | 2,62M | 2,85M | -232k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 23k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (48%) | 4,45M | 2,73M | 1,36M | 1,37M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (7,02M). Melhor lucro seguro: Prison -3 (2,61M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 7,02M | 3,48M | 1,02M | 2,46M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (35%) | 6,02M | 2,03M | 1,07M | 959k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (29%) | 6,01M | 2,98M | 848k | 2,13M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 5,97M | 3,00M | 1,02M | 1,98M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 5,93M | 2,82M | 1,03M | 1,80M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (36%) | 5,86M | 3,57M | 1,02M | 2,55M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,61M/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 4,97M | 3,00M | 949k | 2,05M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 4,89M | 2,73M | 1,19M | 1,54M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (38%) | 4,41M | 2,66M | 1,08M | 1,58M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (35%) | 4,37M | 2,98M | 1,13M | 1,85M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 3,76M | 2,17M | 999k | 1,17M | 1,5 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 3,45M | 2,26M | 1,15M | 1,11M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (70%) | 7,00M | 2,79M | 2,49M | 308k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 4: 396k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (48%) | 6,30M | 3,74M | 1,07M | 2,67M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (59%) | 5,61M | 3,39M | 1,25M | 2,14M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (64%) | 4,77M | 2,72M | 2,76M | -33k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 169k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (44%) | 4,60M | 2,83M | 1,27M | 1,56M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Winter Court (7,16M). Melhor lucro seguro: Prison -3 (2,73M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | 7,16M | 3,55M | 957k | 2,59M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (39%) | 6,38M | 2,15M | 1,05M | 1,10M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | 6,33M | 3,02M | 1,03M | 1,99M | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | 6,21M | 3,12M | 1,01M | 2,11M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (27%) | 6,03M | 2,99M | 807k | 2,19M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (33%) | 6,02M | 3,67M | 985k | 2,68M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,73M/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 5,37M | 3,00M | 1,25M | 1,75M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 5,37M | 3,09M | 1,29M | 1,80M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (33%) | 5,13M | 3,10M | 922k | 2,17M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (39%) | 4,61M | 2,78M | 1,05M | 1,73M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 4,56M | 2,80M | 1,10M | 1,70M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (32%) | 4,50M | 3,07M | 1,09M | 1,98M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | 4,23M | 2,77M | 1,36M | 1,41M | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (65%) | 7,16M | 2,86M | 2,39M | 473k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 558k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (44%) | 6,49M | 3,85M | 1,02M | 2,83M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (55%) | 5,78M | 3,49M | 1,17M | 2,32M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (59%) | 4,92M | 2,81M | 2,66M | 152k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 302k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Winter Court (7,35M). Melhor lucro seguro: Prison -3 (2,87M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | 7,35M | 3,64M | 914k | 2,72M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 6,53M | 2,20M | 1,01M | 1,19M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (38%) | 6,46M | 3,08M | 1,00M | 2,08M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | 6,35M | 3,19M | 960k | 2,22M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25%; recebe 95% do dano físico, mas 110% de earth: uma arma com bond de earth serve melhor |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (25%) | 6,20M | 3,08M | 772k | 2,30M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (30%) | 6,15M | 3,74M | 941k | 2,80M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,87M/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (37%) | 5,56M | 3,20M | 1,20M | 2,00M | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | 5,47M | 3,05M | 1,13M | 1,92M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (31%) | 5,30M | 3,20M | 896k | 2,31M | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (38%) | 4,87M | 3,00M | 1,08M | 1,91M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (36%) | 4,75M | 2,86M | 1,02M | 1,85M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (39%) | 4,68M | 3,19M | 1,09M | 2,10M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; recebe 80% do dano físico, mas 100% de earth: uma arma com bond de earth serve melhor |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (40%) | 4,56M | 2,98M | 1,43M | 1,55M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 1,58M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (61%) | 7,26M | 2,90M | 2,17M | 734k | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (41%) | 6,59M | 3,91M | 972k | 2,94M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (52%) | 5,90M | 3,57M | 1,07M | 2,50M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (55%) | 5,09M | 2,91M | 2,56M | 349k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; recebe 84% do dano físico, mas 104% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: 448k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Winter Court (7,49M). Melhor lucro seguro: True Asura (3,09M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (29%) | 7,49M | 3,71M | 869k | 2,84M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | 6,80M | 4,03M | 937k | 3,09M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (34%) | 6,75M | 2,28M | 975k | 1,30M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (35%) | 6,64M | 3,17M | 966k | 2,20M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (57%) | 7,46M | 2,98M | 2,15M | 824k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 907k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (58%) | 5,43M | 875k | 2,11M | -1,23M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -633k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (99%) | 7,55M | 4,62M | 3,48M | 1,14M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,20M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (118%) | 6,99M | 4,44M | 5,28M | -846k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -523k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (134%) | 6,94M | 4,69M | 5,52M | -830k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -295k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (140%) | 6,46M | 5,14M | 6,69M | -1,55M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -653k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (103%) | 5,80M | 3,38M | 4,18M | -801k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -409k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (135%) | 5,76M | 3,07M | 5,61M | -2,54M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,53M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (98%) | 5,38M | 2,73M | 4,55M | -1,82M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -868k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (106%) | 4,02M | 2,53M | 3,21M | -681k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (120%) | 3,40M | 1,87M | 6,13M | -4,25M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,55M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Winter Court (7,63M). Melhor lucro seguro: True Asura (3,20M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (27%) | 7,63M | 3,78M | 831k | 2,94M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 7,00M | 4,03M | 1,44M | 2,59M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (36%) | 6,92M | 4,10M | 899k | 3,20M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (32%) | 6,88M | 2,32M | 940k | 1,38M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (53%) | 7,51M | 3,00M | 1,93M | 1,07M | 6,0 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (55%) | 5,55M | 895k | 2,00M | -1,10M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -582k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (93%) | 7,76M | 4,75M | 3,38M | 1,37M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,42M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (111%) | 7,17M | 4,55M | 5,17M | -614k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -346k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (126%) | 7,15M | 4,84M | 5,43M | -592k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: -83k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (130%) | 7,05M | 3,76M | 6,81M | -3,05M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,39M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (132%) | 6,67M | 5,31M | 6,61M | -1,30M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -476k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (97%) | 5,96M | 3,47M | 4,08M | -609k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -251k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (92%) | 5,52M | 2,80M | 4,43M | -1,63M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -723k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (100%) | 4,14M | 2,61M | 3,12M | -510k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (113%) | 3,51M | 1,93M | 6,03M | -4,10M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,43M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Winter Court (7,81M). Melhor lucro seguro: True Asura (3,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (25%) | 7,81M | 3,87M | 811k | 3,05M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 7,47M | 4,30M | 1,53M | 2,77M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (34%) | 7,14M | 4,23M | 872k | 3,36M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (31%) | 7,03M | 3,35M | 898k | 2,45M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (50%) | 7,84M | 3,13M | 1,96M | 1,17M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,25M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (52%) | 5,74M | 925k | 1,91M | -985k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -530k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (87%) | 7,98M | 4,88M | 3,28M | 1,60M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,64M/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (104%) | 7,38M | 4,69M | 5,05M | -359k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -152k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (119%) | 7,38M | 4,99M | 5,32M | -330k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 148k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (122%) | 7,30M | 3,89M | 6,74M | -2,85M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,24M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (124%) | 6,89M | 5,48M | 6,48M | -995k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -278k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (91%) | 6,16M | 3,59M | 4,01M | -419k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -93k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (87%) | 5,70M | 2,89M | 4,34M | -1,45M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -581k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (94%) | 4,27M | 2,69M | 3,03M | -341k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (106%) | 3,63M | 2,00M | 5,93M | -3,94M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,31M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Winter Court (8,07M). Melhor lucro seguro: True Asura (3,47M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (24%) | 8,07M | 4,00M | 786k | 3,21M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (36%) | 7,63M | 4,39M | 1,44M | 2,95M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (32%) | 7,28M | 4,32M | 844k | 3,47M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (28%) | 7,17M | 2,42M | 881k | 1,54M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (47%) | 7,98M | 3,19M | 1,86M | 1,32M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,40M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (49%) | 5,92M | 955k | 1,84M | -888k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -486k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (83%) | 8,18M | 5,00M | 3,19M | 1,81M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 1,85M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (112%) | 7,58M | 5,12M | 5,22M | -99k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 354k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (99%) | 7,58M | 4,81M | 4,95M | -140k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 14k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (116%) | 7,46M | 3,98M | 6,60M | -2,62M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -1,09M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (118%) | 7,07M | 5,63M | 6,37M | -741k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -110k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (87%) | 6,34M | 3,70M | 3,94M | -238k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 53k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (82%) | 5,86M | 2,97M | 4,24M | -1,27M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -447k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (89%) | 4,38M | 2,77M | 2,94M | -179k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (101%) | 3,73M | 2,06M | 5,84M | -3,78M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,19M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Winter Court (8,14M). Melhor lucro seguro: True Asura (3,84M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | 8,14M | 4,03M | 751k | 3,28M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 96% do dano físico, mas 114% de earth: uma arma com bond de earth serve melhor |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (39%) | 7,93M | 4,70M | 860k | 3,84M | 3,7 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 7,85M | 4,52M | 1,36M | 3,16M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (26%) | 7,36M | 2,48M | 855k | 1,63M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (78%) | 8,37M | 5,12M | 3,09M | 2,03M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16%; mais lucro com puxadas de até 3: 2,06M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | 8,12M | 3,24M | 1,76M | 1,48M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro com puxadas de até 6: 1,56M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (46%) | 6,07M | 979k | 1,75M | -766k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -441k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (78%) | 6,03M | 3,06M | 4,14M | -1,08M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -300k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (106%) | 7,80M | 5,28M | 5,14M | 139k | 4,2 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro com puxadas de até 2: 568k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (94%) | 7,74M | 4,92M | 4,83M | 89k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 192k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (110%) | 7,67M | 4,09M | 6,49M | -2,40M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 100% do dano físico, mas 118% de earth: uma arma com bond de earth serve melhor; mais lucro um grupo por vez: -934k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (112%) | 7,28M | 5,79M | 6,28M | -485k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: 66k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (82%) | 6,51M | 3,79M | 3,84M | -48k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 210k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (84%) | 4,54M | 2,87M | 2,88M | -13k | 1,7 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (95%) | 3,86M | 2,12M | 5,76M | -3,64M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; recebe 67% do dano físico, mas 118% de energy: uma arma com bond de energy serve melhor; mais lucro um grupo por vez: -2,06M/h |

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
