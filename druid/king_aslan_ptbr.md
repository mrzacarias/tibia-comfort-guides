# Hunts instanciadas do King Aslan: druid (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um druid solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../game_mechanics_ptbr.md#como-os-números-são-feitos), adaptado para druid e calibrado com duas hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o druid típico aguenta com segurança: 50: nenhuma segura; 100: 1,02M (Ancient Scarab); 150: 1,23M (West Oramond); 200: 2,10M (Hero Fortress); 250: 2,30M (Hero Fortress); 300: 2,61M (Hero Fortress); 400: 2,69M (Hero Fortress); 500: 2,85M (Hero Fortress); 600: 4,89M (Asura Mirror); 800: 5,31M (Asura Mirror); 1000: 5,89M (Prison -3).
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

## Os números deste guia
Como o modelo funciona: [Mecânicas do jogo](../game_mechanics_ptbr.md#como-os-números-são-feitos). O que este guia acrescenta:

- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um druid típico: magic level 95 no 200, depois mais ou menos um level a cada 25 (100 no 300, 108 no 500, 120 no 1000), o equipamento de mago das estimativas públicas com spellbook, a vida da Roda do Destino, uma dream blossom staff a partir do 80 e nenhum imbuement (como nas hunts testadas). O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); o Forked Glacier, novo demais para o Canary, usa o base power do TibiaWiki do mesmo jeito; a força do Strong Ice Wave com o upgrade da Roda foi ajustada nas duas hunts testadas. Magias de área acertam a puxada toda; o Forked Glacier pula para 7 monstros.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) com 10 monstros (ou quantos os spawns deixam juntar) em você (4 no corpo a corpo, o resto à distância, na mistura de sempre da instância): cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura vita`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida (no máximo 4 monstros colados em você: um meio box encostado numa parede tem 5, um box de canto 3). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- **Contínuo** é o dano que você toma por hora comparado com a sua magia de cura mais forte usada a cada segundo (100%: ela cura sem parar só para acompanhar; acima disso, as potions cobrem o resto). **Leve** é até 75%, **Pesado** até 150%, **Pesado demais** acima: nem a magia e uma potion por segundo dão conta direito.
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

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Glacial Rod (65: gelo, magic level +1) ou Muck Rod (65: terra, +1), depois Dream Blossom Staff (80: energia, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) ou Spellbook of Dark Mysteries (80: +3); um robe elemental (50: +8% contra um elemento, −8% contra outro) ou Calopteryx Cape (80: magic level +1, gelo 5%); Batwing Hat (50: magic level +1), depois Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Underworld Rod, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, botas elementais.
- **Impacto:** Spellbook of Warding para Spellbook of Dark Mysteries é magic level +2, uns +3,2% de dano de magia no level 80 (magic level 58).

Nenhuma instância é segura para o druid típico no 50; a menos perigosa: Cyclop Edron (44% da sua vida na pior rodada).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (67%) | Leve (16%) | 801k | 410k | 125k | 286k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (55%) | Leve (9%) | 706k | 507k | 100k | 408k | 3,5 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Difícil (44%) | Leve (8%) | 409k | 125k | 84k | 40k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (826%) | Pesado (150%) | 1,97M | 1,22M | 733k | 483k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (105%) | Leve (37%) | 1,08M | 569k | 233k | 336k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (653%) | Pesado (126%) | 896k | 474k | 677k | -203k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 100%; mais lucro um grupo por vez: -94k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Mortal (153%) | Leve (36%) | 814k | 0 | 292k | -292k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -38k/h |

## Levels 100–150

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Glacial Rod (65: gelo, magic level +1) ou Muck Rod (65: terra, +1), depois Dream Blossom Staff (80: energia, 2 slots); Spellbook of Mind Control (50: magic level +2), Spellscroll of Prophecies (70: +3) ou Spellbook of Dark Mysteries (80: +3); um robe elemental (50: +8% contra um elemento, −8% contra outro) ou Calopteryx Cape (80: magic level +1, gelo 5%); Batwing Hat (50: magic level +1), depois Yalahari Mask (80: magic level +2); Oriental Shoes (80: speed +15); Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Underworld Rod, Spellbook of Warding, Focus Cape, Zaoan Legs, Batwing Hat, botas elementais.
- **Impacto:** Spellbook of Warding para Spellbook of Dark Mysteries é magic level +2, uns +3,2% de dano de magia no level 80 (magic level 58).

Melhor XP segura: Ancient Scarab (1,02M). Melhor lucro seguro: Stonerefiner (467k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (37%) | Leve (8%) | 1,02M | 523k | 118k | 405k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (29%) | Leve (3%) | 792k | 569k | 114k | 455k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | Leve (3%) | 511k | 156k | 79k | 77k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 4: 103k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (58%) | Leve (18%) | 1,56M | 823k | 214k | 609k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (78%) | Leve (21%) | 1,25M | 0 | 276k | -276k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -3k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (439%) | Pesado (82%) | 2,94M | 1,82M | 471k | 1,35M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (339%) | Leve (74%) | 1,71M | 902k | 506k | 396k | 2,2 | Gazer Spectre 100%; mais lucro com puxadas de até 3: 432k/h |

## Levels 150–200

**Gear**

- **Realista:** Dream Blossom Staff, depois Deepling Ceremonial Dagger (180: gelo, magic level +1, 2 slots); Spellbook of Vigilance (130: +3, terra 3%), Book of Lies (150: +4, 1 slot) ou Spirit Guide (180: +4, energia 6%); Royal Scale Robe (100: +2, fogo 5%), Furious Frock (130: +2) ou Dream Shroud (180: +3, energia 10%); fique com a Yalahari Mask (+2, 1 slot pro Void; o Gill Gugel também dá +2 mas não tem slot de imbuement); Gill Legs (150: +1) ou Soulful Legs (180: +1, sagrado 8%); Make-Do Boots (150: +1, gelo 6%) ou Pair of Dreamwalkers (180: +1, terra 8%); Foxtail Amulet (100: físico 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), missão The Curse Spreads), Butterfly Ring.
- **Barato:** fique com o gear do 50–120: Dream Blossom Staff, Spellbook of Dark Mysteries, Calopteryx Cape, Yalahari Mask, Oriental Shoes, Butterfly Ring.
- **Impacto:** cada magic level de gear dá uns +1,1% de dano de magia no level 150 (magic level 85); um set inteiro de peças +2 e +3 soma uns +10,8%.

Melhor XP segura: West Oramond (1,23M). Melhor lucro seguro: Stonerefiner (703k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (40%) | Leve (15%) | 1,23M | 600k | 201k | 400k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (20%) | Leve (3%) | 1,09M | 781k | 89k | 692k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (26%) | Leve (6%) | 1,06M | 545k | 109k | 436k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (16%) | Leve (2%) | 586k | 179k | 68k | 111k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (42%) | Leve (14%) | 1,89M | 997k | 195k | 802k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (55%) | Leve (17%) | 1,50M | 0 | 256k | -256k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (194%) | Leve (38%) | 2,38M | 1,81M | 303k | 1,50M | 4,0 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (355%) | Leve (64%) | 2,17M | 1,17M | 420k | 748k | 3,5 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro com puxadas de até 4: 775k/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (435%) | Pesado (121%) | 697k | 210k | 1,06M | -850k | 4,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -468k/h |

## Levels 200–250

**Gear**

- **Realista:** Rod of Destruction (200: gelo, 2 slots), Cobra Rod (220: terra, magic level +2) ou Deepling Fork (230: gelo, +2), depois Naga Rod (250: gelo, +2, magic level de gelo +1) ou Lion Rod (270: +2); um raiment elemental (200: +4, +8% contra um elemento, −8% contra outro), Bear Skin (230: +4, terra 11%) ou Stoic Iks Cuirass (250: +4, morte 5%); Gnome Helmet (200: +2, 2 slots) ou Eldritch Hood (250: +2, terra 7%, 2 slots); Gnome Legs (200: +2, energia 7%) ou Midnight Sarong (250: +2, gelo 7%); Mutant Bone Boots (250: +1, morte 3%); Creamy Grimoire (200: +3, Magic Shield +150 e +3%) ou Lion Spellbook (220: +4, físico 3%, gelo 7%).
- **Barato:** Deepling Ceremonial Dagger, Spirit Guide, Dream Shroud, Yalahari Mask, Gill Legs, Make-Do Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** uma armadura +4 sobre uma +2 dá uns +1,8% de dano de magia no level 250 (magic level 98).

Melhor XP segura: Hero Fortress (2,10M). Melhor lucro seguro: Hero Fortress (927k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (32%) | Leve (12%) | 2,10M | 1,11M | 181k | 927k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (28%) | Leve (12%) | 1,23M | 601k | 154k | 447k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (19%) | Leve (5%) | 1,13M | 579k | 100k | 479k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (14%) | Leve (2%) | 1,06M | 762k | 91k | 671k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (12%) | Leve (2%) | 644k | 196k | 49k | 148k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (43%) | Leve (16%) | 313k | 0 | 44k | -44k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: 0/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (140%) | Leve (34%) | 2,72M | 2,06M | 291k | 1,77M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (259%) | Leve (56%) | 2,46M | 1,33M | 388k | 938k | 3,5 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro com puxadas de até 4: 970k/h |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (340%) | Pesado (109%) | 832k | 251k | 971k | -721k | 4,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe 30% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -348k/h |

## Levels 250–300

**Gear**

- **Realista:** Rod of Destruction (200: gelo, 2 slots), Cobra Rod (220: terra, magic level +2) ou Deepling Fork (230: gelo, +2), depois Naga Rod (250: gelo, +2, magic level de gelo +1) ou Lion Rod (270: +2); um raiment elemental (200: +4, +8% contra um elemento, −8% contra outro), Bear Skin (230: +4, terra 11%) ou Stoic Iks Cuirass (250: +4, morte 5%); Gnome Helmet (200: +2, 2 slots) ou Eldritch Hood (250: +2, terra 7%, 2 slots); Gnome Legs (200: +2, energia 7%) ou Midnight Sarong (250: +2, gelo 7%); Mutant Bone Boots (250: +1, morte 3%); Creamy Grimoire (200: +3, Magic Shield +150 e +3%) ou Lion Spellbook (220: +4, físico 3%, gelo 7%).
- **Barato:** Deepling Ceremonial Dagger, Spirit Guide, Dream Shroud, Yalahari Mask, Gill Legs, Make-Do Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** uma armadura +4 sobre uma +2 dá uns +1,8% de dano de magia no level 250 (magic level 98).

Melhor XP segura: Hero Fortress (2,30M). Melhor lucro seguro: Hero Fortress (1,02M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (26%) | Leve (12%) | 2,30M | 1,21M | 190k | 1,02M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (23%) | Leve (12%) | 1,36M | 663k | 157k | 505k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (15%) | Leve (5%) | 1,22M | 627k | 101k | 526k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (12%) | Leve (2%) | 1,13M | 811k | 96k | 715k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (10%) | Leve (2%) | 693k | 211k | 42k | 169k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Difícil (46%) | Leve (15%) | 2,20M | 1,71M | 226k | 1,49M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (372%) | Pesado (126%) | 4,22M | 1,68M | 1,12M | 567k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (175%) | Leve (63%) | 3,71M | 2,26M | 456k | 1,80M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Mortal (83%) | Leve (34%) | 3,67M | 1,53M | 299k | 1,23M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (184%) | Leve (60%) | 3,48M | 1,73M | 434k | 1,30M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (352%) | Pesado (101%) | 3,40M | 1,72M | 658k | 1,06M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (184%) | Leve (75%) | 3,29M | 1,11M | 517k | 591k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (178%) | Pesado (87%) | 3,24M | 1,60M | 550k | 1,05M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (222%) | Leve (75%) | 2,72M | 1,22M | 487k | 730k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (168%) | Leve (71%) | 2,59M | 1,24M | 516k | 725k | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro com puxadas de até 4: 761k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Mortal (89%) | Leve (43%) | 2,16M | 1,41M | 400k | 1,01M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (153%) | Leve (53%) | 1,63M | 750k | 362k | 388k | 2,9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (92%) | Leve (33%) | 1,31M | 836k | 301k | 535k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (106%) | Leve (56%) | 833k | 498k | 456k | 42k | 3,1 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais; mais lucro com puxadas de até 4: 86k/h |

## Levels 300–350

**Gear**

- **Realista:** Falcon Rod (300: terra, magic level +3), Inferniarch Rod (300: +3, magic level de terra +1) ou Amber Rod (330: gelo, +2, magic level de gelo +2); Eldritch Tome (300: +4, magic level de terra +1, Magic Shield +80 e +8%) ou Stag Scrolls (350: +5); Midnight Tunic (300: +4, físico 3%) ou Mystical Dragon Robe (300: +3, magic level de terra +1, fogo 12%); Falcon Circlet (300: +2, fogo 9%, 2 slots); Mutant Bone Kilt (300: +2, físico 3%); Stag Boots (350: +1, magic level de terra +1, energia 8%).
- **Barato:** Naga Rod, Lion Spellbook, Bear Skin, Gnome Helmet, Gnome Legs, Mutant Bone Boots.
- **Impacto:** Lion Spellbook para Stag Scrolls é magic level +1, uns +0,8% no level 350; Powerful Epiphany (+4) dá uns +3,3%, então gaste antes em imbuements.

Melhor XP segura: Hero Fortress (2,61M). Melhor lucro seguro: Iksupan (1,77M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (22%) | Leve (13%) | 2,61M | 1,37M | 204k | 1,17M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (39%) | Leve (16%) | 2,59M | 2,02M | 245k | 1,77M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (19%) | Leve (13%) | 1,53M | 744k | 167k | 576k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (13%) | Leve (5%) | 1,36M | 696k | 106k | 590k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | Leve (2%) | 1,22M | 879k | 104k | 775k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (8%) | Leve (2%) | 743k | 227k | 45k | 182k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22%; recebe 93% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 4: 202k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (69%) | Leve (38%) | 4,28M | 1,78M | 334k | 1,45M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (73%) | Leve (48%) | 2,58M | 1,68M | 446k | 1,23M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (76%) | Leve (37%) | 1,54M | 982k | 337k | 644k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (313%) | Pesado (137%) | 4,90M | 1,96M | 1,21M | 753k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (146%) | Leve (70%) | 4,37M | 2,66M | 505k | 2,15M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (154%) | Leve (65%) | 4,05M | 2,01M | 478k | 1,53M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (295%) | Pesado (110%) | 3,94M | 1,99M | 674k | 1,32M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (154%) | Pesado (82%) | 3,84M | 1,29M | 574k | 719k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (148%) | Pesado (96%) | 3,81M | 1,89M | 612k | 1,27M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (186%) | Pesado (84%) | 3,23M | 1,45M | 548k | 901k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (141%) | Pesado (78%) | 3,05M | 1,46M | 578k | 884k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro com puxadas de até 4: 940k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (127%) | Leve (60%) | 1,96M | 902k | 410k | 492k | 2,9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Mortal (88%) | Leve (63%) | 1,00M | 599k | 512k | 87k | 3,1 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais; mais lucro com puxadas de até 4: 135k/h |

## Levels 350–400

**Gear**

- **Realista:** Falcon Rod (300: terra, magic level +3), Inferniarch Rod (300: +3, magic level de terra +1) ou Amber Rod (330: gelo, +2, magic level de gelo +2); Eldritch Tome (300: +4, magic level de terra +1, Magic Shield +80 e +8%) ou Stag Scrolls (350: +5); Midnight Tunic (300: +4, físico 3%) ou Mystical Dragon Robe (300: +3, magic level de terra +1, fogo 12%); Falcon Circlet (300: +2, fogo 9%, 2 slots); Mutant Bone Kilt (300: +2, físico 3%); Stag Boots (350: +1, magic level de terra +1, energia 8%).
- **Barato:** Naga Rod, Lion Spellbook, Bear Skin, Gnome Helmet, Gnome Legs, Mutant Bone Boots.
- **Impacto:** Lion Spellbook para Stag Scrolls é magic level +1, uns +0,8% no level 350; Powerful Epiphany (+4) dá uns +3,3%, então gaste antes em imbuements.

Melhor XP segura: Iksupan (2,64M). Melhor lucro seguro: Iksupan (1,82M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (34%) | Leve (16%) | 2,64M | 2,06M | 240k | 1,82M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (19%) | Leve (12%) | 2,61M | 1,37M | 203k | 1,17M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (17%) | Leve (12%) | 1,55M | 754k | 168k | 586k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (11%) | Leve (4%) | 1,34M | 684k | 112k | 572k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | Leve (2%) | 1,25M | 896k | 114k | 783k | 3,3 | Stonerefiner 100% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (58%) | Leve (36%) | 4,37M | 1,82M | 331k | 1,49M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (78%) | Leve (35%) | 3,52M | 2,68M | 327k | 2,35M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (62%) | Leve (46%) | 2,63M | 1,71M | 441k | 1,27M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (65%) | Leve (36%) | 1,64M | 1,05M | 379k | 666k | 1,7 | Fury 100%; recebe 70% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro com puxadas de até 2: 698k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (74%) | Leve (61%) | 1,04M | 621k | 499k | 122k | 3,1 | Undead Dragon 24%, Spectre 22%, Nightmare 18%; recebe só 54% do dano de ice: as kills demoram mais; mais lucro com puxadas de até 4: 171k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (269%) | Pesado (133%) | 5,06M | 2,02M | 1,17M | 846k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; recebe 83% do dano de ice, mas 110% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (125%) | Leve (67%) | 4,46M | 2,72M | 494k | 2,22M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (132%) | Leve (63%) | 4,17M | 2,07M | 471k | 1,60M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (254%) | Pesado (105%) | 3,99M | 2,02M | 643k | 1,38M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (131%) | Pesado (80%) | 3,97M | 1,34M | 566k | 773k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (127%) | Pesado (93%) | 3,93M | 1,95M | 599k | 1,35M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (160%) | Pesado (81%) | 3,31M | 1,49M | 534k | 951k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (120%) | Pesado (76%) | 3,16M | 1,51M | 565k | 949k | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro com puxadas de até 4: 973k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (109%) | Leve (58%) | 2,01M | 928k | 401k | 526k | 2,9 | Gazer Spectre 39%, Burster Spectre 24%, Ripper Spectre 22% |

## Levels 400–450

**Gear**

- **Realista:** Soulhexer (400: gelo, magic level +4) ou Crypt Jaw (450: +4); Arboreal Tome (400: +5, magic level de gelo +1, energia 6%); Soulshroud (400: +4, morte 10%, 2 slots); Arboreal Crown (400: +3, gelo 9%, 2 slots); Soulstrider (400: +3, fogo 10%); Sanguine Galoshes (500: +2, speed +10, fogo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Hero Fortress (2,69M). Melhor lucro seguro: Iksupan (1,86M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (17%) | Leve (12%) | 2,69M | 1,42M | 201k | 1,22M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (50%) | Leve (36%) | 4,60M | 1,92M | 322k | 1,59M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (68%) | Leve (35%) | 3,76M | 2,86M | 318k | 2,54M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (80%) | Leve (55%) | 3,29M | 1,74M | 406k | 1,33M | 2,2 | Gazer Spectre 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (53%) | Leve (46%) | 2,80M | 1,82M | 434k | 1,38M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (124%) | Leve (73%) | 4,81M | 2,41M | 477k | 1,94M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (133%) | Leve (67%) | 4,64M | 2,21M | 484k | 1,73M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (231%) | Pesado (112%) | 3,98M | 2,29M | 855k | 1,44M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (172%) | Pesado (96%) | 3,50M | 1,95M | 621k | 1,33M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (177%) | Pesado (78%) | 3,33M | 2,27M | 548k | 1,72M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (186%) | Pesado (79%) | 3,32M | 1,97M | 496k | 1,47M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (107%) | Pesado (80%) | 3,23M | 1,95M | 498k | 1,46M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (178%) | Pesado (88%) | 3,19M | 1,96M | 512k | 1,45M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (210%) | Pesado (111%) | 3,13M | 2,05M | 814k | 1,24M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (217%) | Pesado (145%) | 3,06M | 1,75M | 1,29M | 459k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (125%) | Leve (54%) | 2,41M | 1,45M | 426k | 1,03M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (176%) | Pesado (86%) | 177k | 107k | 755k | -649k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -363k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realista:** Soulhexer (400: gelo, magic level +4) ou Crypt Jaw (450: +4); Arboreal Tome (400: +5, magic level de gelo +1, energia 6%); Soulshroud (400: +4, morte 10%, 2 slots); Arboreal Crown (400: +3, gelo 9%, 2 slots); Soulstrider (400: +3, fogo 10%); Sanguine Galoshes (500: +2, speed +10, fogo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Hero Fortress (2,76M). Melhor lucro seguro: Iksupan (1,87M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (15%) | Leve (11%) | 2,76M | 1,46M | 193k | 1,26M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (45%) | Leve (34%) | 4,65M | 1,94M | 314k | 1,62M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (60%) | Leve (33%) | 3,76M | 2,86M | 311k | 2,55M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (70%) | Leve (52%) | 3,29M | 1,74M | 393k | 1,34M | 2,2 | Gazer Spectre 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (46%) | Leve (44%) | 2,81M | 1,83M | 424k | 1,40M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (110%) | Leve (71%) | 4,98M | 2,50M | 469k | 2,03M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (117%) | Leve (65%) | 4,79M | 2,28M | 478k | 1,81M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (205%) | Pesado (109%) | 4,10M | 2,36M | 812k | 1,55M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (153%) | Pesado (93%) | 3,57M | 1,99M | 581k | 1,41M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (157%) | Pesado (76%) | 3,46M | 2,36M | 540k | 1,82M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (165%) | Pesado (76%) | 3,38M | 2,00M | 482k | 1,52M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (94%) | Pesado (77%) | 3,33M | 2,01M | 487k | 1,52M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (158%) | Pesado (85%) | 3,25M | 2,00M | 499k | 1,50M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (186%) | Pesado (108%) | 3,21M | 2,11M | 760k | 1,35M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (193%) | Pesado (141%) | 3,16M | 1,80M | 1,24M | 564k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (111%) | Leve (52%) | 2,47M | 1,49M | 418k | 1,07M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (157%) | Pesado (83%) | 177k | 107k | 713k | -606k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -357k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realista:** Soulhexer (400: gelo, magic level +4) ou Crypt Jaw (450: +4); Arboreal Tome (400: +5, magic level de gelo +1, energia 6%); Soulshroud (400: +4, morte 10%, 2 slots); Arboreal Crown (400: +3, gelo 9%, 2 slots); Soulstrider (400: +3, fogo 10%); Sanguine Galoshes (500: +2, speed +10, fogo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Hero Fortress (2,85M). Melhor lucro seguro: Iksupan (1,88M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | Leve (11%) | 2,85M | 1,50M | 188k | 1,32M | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (41%) | Leve (33%) | 4,73M | 1,97M | 308k | 1,66M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (53%) | Leve (31%) | 3,76M | 2,86M | 304k | 2,55M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Difícil (62%) | Leve (54%) | 3,69M | 1,95M | 458k | 1,50M | 2,2 | Gazer Spectre 100% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (42%) | Leve (42%) | 2,85M | 1,85M | 416k | 1,44M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (98%) | Leve (68%) | 5,06M | 2,54M | 456k | 2,08M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (105%) | Leve (63%) | 4,90M | 2,34M | 466k | 1,87M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (184%) | Pesado (107%) | 4,23M | 2,44M | 769k | 1,67M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (137%) | Pesado (91%) | 3,70M | 2,06M | 572k | 1,49M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (141%) | Leve (73%) | 3,54M | 2,41M | 527k | 1,88M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (148%) | Leve (74%) | 3,45M | 2,05M | 470k | 1,58M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Mortal (84%) | Pesado (76%) | 3,44M | 2,08M | 478k | 1,60M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (142%) | Pesado (84%) | 3,40M | 2,09M | 494k | 1,60M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (167%) | Pesado (105%) | 3,31M | 2,17M | 708k | 1,46M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (173%) | Pesado (138%) | 3,28M | 1,88M | 1,20M | 675k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (99%) | Leve (51%) | 2,55M | 1,54M | 412k | 1,13M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (140%) | Pesado (81%) | 177k | 107k | 686k | -579k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -350k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realista:** Soulhexer (400: gelo, magic level +4) ou Crypt Jaw (450: +4); Arboreal Tome (400: +5, magic level de gelo +1, energia 6%); Soulshroud (400: +4, morte 10%, 2 slots); Arboreal Crown (400: +3, gelo 9%, 2 slots); Soulstrider (400: +3, fogo 10%); Sanguine Galoshes (500: +2, speed +10, fogo 8%). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Rod, Eldritch Tome, Midnight Tunic, Falcon Circlet, Mutant Bone Kilt, Stag Boots.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada magic level e proteção a mais é lucro.

Melhor XP segura: Asura Mirror (4,87M). Melhor lucro seguro: Iksupan (1,90M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (37%) | Leve (32%) | 4,87M | 2,03M | 306k | 1,72M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (73%) | Leve (47%) | 5,20M | 3,22M | 346k | 2,87M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (77%) | Leve (59%) | 4,98M | 3,03M | 453k | 2,58M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (79%) | Pesado (83%) | 4,37M | 2,16M | 550k | 1,61M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10%; recebe 63% do dano de ice, mas 114% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (47%) | Leve (30%) | 3,76M | 2,86M | 298k | 2,56M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (76%) | Leve (73%) | 3,52M | 2,13M | 469k | 1,66M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (89%) | Leve (67%) | 5,20M | 2,61M | 447k | 2,16M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (95%) | Leve (62%) | 5,05M | 2,41M | 461k | 1,95M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (167%) | Pesado (104%) | 4,35M | 2,51M | 725k | 1,78M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (124%) | Pesado (88%) | 3,78M | 2,11M | 558k | 1,55M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (128%) | Leve (72%) | 3,66M | 2,50M | 520k | 1,98M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (134%) | Leve (71%) | 3,52M | 2,09M | 459k | 1,63M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (128%) | Pesado (80%) | 3,45M | 2,12M | 477k | 1,64M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (152%) | Pesado (102%) | 3,41M | 2,23M | 658k | 1,57M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (157%) | Pesado (134%) | 3,37M | 1,93M | 1,15M | 778k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (89%) | Leve (50%) | 2,64M | 1,60M | 409k | 1,19M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (127%) | Pesado (79%) | 177k | 107k | 676k | -570k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -345k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Sanguine Rod (600: terra, magic level +4, magic level de gelo e terra +1) com Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (4,89M). Melhor lucro seguro: Iksupan (1,90M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (34%) | Leve (31%) | 4,89M | 2,04M | 300k | 1,74M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (66%) | Leve (48%) | 5,50M | 3,41M | 342k | 3,06M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (71%) | Leve (58%) | 5,09M | 3,10M | 446k | 2,65M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (75%) | Leve (55%) | 4,75M | 2,36M | 427k | 1,93M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (74%) | Leve (71%) | 4,56M | 1,54M | 518k | 1,02M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (69%) | Leve (72%) | 3,61M | 2,18M | 463k | 1,72M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Mortal (81%) | Leve (66%) | 5,30M | 2,66M | 441k | 2,22M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Mortal (87%) | Leve (60%) | 5,13M | 2,45M | 453k | 1,99M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (153%) | Pesado (102%) | 4,44M | 2,56M | 691k | 1,86M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (113%) | Pesado (87%) | 3,85M | 2,15M | 551k | 1,60M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (117%) | Leve (70%) | 3,69M | 2,52M | 510k | 2,01M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (123%) | Leve (70%) | 3,58M | 2,13M | 452k | 1,67M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (117%) | Pesado (80%) | 3,57M | 2,19M | 476k | 1,72M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (139%) | Pesado (100%) | 3,47M | 2,27M | 618k | 1,66M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (144%) | Pesado (132%) | 3,47M | 1,98M | 1,12M | 859k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Mortal (82%) | Leve (49%) | 2,68M | 1,62M | 402k | 1,22M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (116%) | Pesado (78%) | 177k | 107k | 669k | -563k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -340k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Sanguine Rod (600: terra, magic level +4, magic level de gelo e terra +1) com Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,02M). Melhor lucro seguro: Were Lions (2,64M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (31%) | Leve (31%) | 5,02M | 2,09M | 294k | 1,80M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (61%) | Leve (48%) | 5,80M | 3,59M | 335k | 3,25M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (74%) | Leve (64%) | 5,40M | 2,71M | 436k | 2,28M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (65%) | Leve (58%) | 5,28M | 3,21M | 444k | 2,77M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (80%) | Leve (59%) | 5,20M | 2,48M | 445k | 2,03M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (69%) | Leve (53%) | 4,75M | 2,36M | 419k | 1,94M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (68%) | Leve (68%) | 4,59M | 1,55M | 509k | 1,04M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (63%) | Leve (71%) | 3,68M | 2,23M | 458k | 1,77M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (75%) | Leve (48%) | 2,74M | 1,66M | 398k | 1,26M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (141%) | Pesado (100%) | 4,51M | 2,60M | 652k | 1,95M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (104%) | Pesado (85%) | 3,94M | 2,20M | 544k | 1,65M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (108%) | Leve (68%) | 3,74M | 2,55M | 502k | 2,05M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (113%) | Leve (69%) | 3,63M | 2,15M | 443k | 1,71M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (108%) | Pesado (78%) | 3,62M | 2,22M | 469k | 1,76M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (128%) | Pesado (99%) | 3,55M | 2,33M | 593k | 1,74M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (133%) | Pesado (129%) | 3,52M | 2,01M | 1,07M | 939k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (107%) | Pesado (77%) | 177k | 107k | 662k | -556k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -337k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Sanguine Rod (600: terra, magic level +4, magic level de gelo e terra +1) com Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,20M). Melhor lucro seguro: Were Lions (2,81M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (29%) | Leve (30%) | 5,20M | 2,16M | 289k | 1,88M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | Leve (47%) | 5,89M | 3,64M | 324k | 3,32M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (68%) | Leve (63%) | 5,53M | 2,77M | 427k | 2,35M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (60%) | Leve (56%) | 5,40M | 3,29M | 436k | 2,85M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (73%) | Leve (58%) | 5,38M | 2,57M | 442k | 2,12M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (63%) | Leve (52%) | 4,88M | 2,42M | 409k | 2,01M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (63%) | Leve (67%) | 4,73M | 1,59M | 502k | 1,09M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (58%) | Leve (69%) | 3,76M | 2,27M | 448k | 1,83M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (69%) | Leve (47%) | 2,81M | 1,70M | 394k | 1,30M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (131%) | Pesado (98%) | 4,65M | 2,68M | 615k | 2,06M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (96%) | Pesado (83%) | 4,03M | 2,25M | 533k | 1,71M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (100%) | Leve (68%) | 3,90M | 2,66M | 497k | 2,17M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (105%) | Leve (66%) | 3,70M | 2,19M | 434k | 1,76M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (100%) | Leve (75%) | 3,67M | 2,26M | 457k | 1,80M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (118%) | Pesado (96%) | 3,62M | 2,37M | 580k | 1,79M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (123%) | Pesado (125%) | 3,62M | 2,07M | 1,02M | 1,04M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (99%) | Leve (75%) | 177k | 107k | 654k | -547k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -332k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Sanguine Rod (600: terra, magic level +4, magic level de gelo e terra +1) com Arboreal Tome, Soulshroud, Arboreal Crown, Soulstrider, Sanguine Galoshes e guardian gems, e tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Asura Mirror (5,27M). Melhor lucro seguro: Were Lions (3,00M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (27%) | Leve (29%) | 5,27M | 2,19M | 286k | 1,91M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (52%) | Leve (45%) | 5,93M | 3,67M | 316k | 3,35M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (64%) | Leve (62%) | 5,64M | 2,83M | 420k | 2,41M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (68%) | Leve (57%) | 5,49M | 2,62M | 435k | 2,18M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (55%) | Leve (55%) | 5,46M | 3,33M | 430k | 2,89M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (59%) | Leve (50%) | 4,90M | 2,43M | 402k | 2,03M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (58%) | Leve (65%) | 4,78M | 1,61M | 495k | 1,12M | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (54%) | Leve (68%) | 3,84M | 2,32M | 443k | 1,87M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (64%) | Leve (46%) | 2,89M | 1,74M | 390k | 1,35M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (122%) | Pesado (96%) | 4,71M | 2,71M | 574k | 2,14M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (90%) | Pesado (81%) | 4,10M | 2,29M | 526k | 1,76M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Mortal (93%) | Leve (66%) | 3,92M | 2,67M | 489k | 2,18M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (93%) | Leve (75%) | 3,81M | 2,34M | 457k | 1,89M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (97%) | Leve (65%) | 3,74M | 2,22M | 426k | 1,79M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (114%) | Pesado (124%) | 3,72M | 2,13M | 999k | 1,13M | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (110%) | Pesado (94%) | 3,68M | 2,41M | 571k | 1,84M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (92%) | Leve (74%) | 177k | 107k | 648k | -541k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; recebe 0% do dano de ice, mas 100% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -328k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Moonsilver Spirit Mask (800: magic level +4, físico 3%, energia 8%) no lugar da Arboreal Crown, com Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Asura Mirror (5,31M). Melhor lucro seguro: Were Lions (3,04M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (26%) | Leve (29%) | 5,31M | 2,21M | 282k | 1,93M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (48%) | Leve (44%) | 5,93M | 3,67M | 310k | 3,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (59%) | Leve (60%) | 5,69M | 2,86M | 414k | 2,44M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (51%) | Leve (54%) | 5,56M | 3,39M | 423k | 2,96M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (64%) | Leve (55%) | 5,53M | 2,63M | 428k | 2,21M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (213%) | Pesado demais (237%) | 6,62M | 3,86M | 2,72M | 1,14M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (193%) | Pesado demais (178%) | 6,58M | 4,02M | 1,92M | 2,10M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (243%) | Pesado demais (218%) | 6,06M | 3,85M | 2,52M | 1,33M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (372%) | Pesado demais (361%) | 5,05M | 2,78M | 4,69M | -1,91M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -400k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (336%) | Pesado demais (281%) | 4,84M | 3,85M | 3,45M | 406k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 524k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (328%) | Pesado demais (254%) | 3,80M | 2,57M | 3,03M | -457k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -22k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (354%) | Pesado demais (308%) | 3,79M | 2,39M | 3,89M | -1,50M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -346k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (229%) | Pesado (143%) | 3,47M | 560k | 1,41M | -851k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -187k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (399%) | Pesado demais (364%) | 3,04M | 1,62M | 4,77M | -3,15M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -1,02M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (326%) | Pesado demais (299%) | 2,88M | 1,46M | 3,75M | -2,29M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -510k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Moonsilver Spirit Mask (800: magic level +4, físico 3%, energia 8%) no lugar da Arboreal Crown, com Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Asura Mirror (5,34M). Melhor lucro seguro: Were Lions (3,11M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (24%) | Leve (28%) | 5,34M | 2,22M | 277k | 1,95M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (45%) | Leve (42%) | 5,93M | 3,67M | 305k | 3,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (55%) | Leve (59%) | 5,78M | 2,90M | 410k | 2,49M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (48%) | Leve (52%) | 5,62M | 3,42M | 416k | 3,01M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (60%) | Leve (54%) | 5,60M | 2,67M | 423k | 2,24M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (201%) | Pesado demais (232%) | 6,73M | 3,92M | 2,68M | 1,24M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (181%) | Pesado demais (175%) | 6,70M | 4,09M | 1,88M | 2,21M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (229%) | Pesado demais (215%) | 6,20M | 3,94M | 2,50M | 1,44M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (350%) | Pesado demais (356%) | 5,15M | 2,84M | 4,66M | -1,82M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -346k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (316%) | Pesado demais (277%) | 4,94M | 3,93M | 3,41M | 517k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 2: 611k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (309%) | Pesado demais (250%) | 3,88M | 2,62M | 3,00M | -377k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 30k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (333%) | Pesado demais (303%) | 3,86M | 2,44M | 3,85M | -1,41M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -295k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (215%) | Pesado (141%) | 3,54M | 571k | 1,38M | -809k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -177k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (376%) | Pesado demais (360%) | 3,11M | 1,66M | 4,75M | -3,10M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -974k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (307%) | Pesado demais (294%) | 2,93M | 1,49M | 3,72M | -2,23M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -474k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Moonsilver Spirit Mask (800: magic level +4, físico 3%, energia 8%) no lugar da Arboreal Crown, com Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Asura Mirror (5,26M). Melhor lucro seguro: Were Lions (3,16M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (52%) | Leve (58%) | 5,88M | 2,95M | 406k | 2,54M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (42%) | Leve (40%) | 5,77M | 3,57M | 295k | 3,28M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (56%) | Leve (54%) | 5,73M | 2,73M | 422k | 2,31M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (45%) | Leve (53%) | 5,70M | 3,47M | 419k | 3,05M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (48%) | Leve (49%) | 5,31M | 2,64M | 400k | 2,24M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (189%) | Pesado demais (231%) | 6,93M | 4,04M | 2,70M | 1,34M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (171%) | Pesado demais (171%) | 6,77M | 4,14M | 1,86M | 2,28M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (216%) | Pesado demais (211%) | 6,27M | 3,98M | 2,47M | 1,51M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (331%) | Pesado demais (352%) | 5,27M | 2,90M | 4,65M | -1,75M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -298k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (298%) | Pesado demais (273%) | 5,04M | 4,01M | 3,39M | 611k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 692k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (292%) | Pesado demais (247%) | 3,95M | 2,67M | 2,98M | -307k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 76k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (315%) | Pesado demais (299%) | 3,94M | 2,49M | 3,83M | -1,35M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -250k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (203%) | Pesado (138%) | 3,59M | 580k | 1,35M | -775k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -168k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (355%) | Pesado demais (354%) | 3,16M | 1,69M | 4,72M | -3,03M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -937k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (290%) | Pesado demais (290%) | 2,98M | 1,51M | 3,68M | -2,17M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -437k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Moonsilver Spirit Mask (800: magic level +4, físico 3%, energia 8%) no lugar da Arboreal Crown, com Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Were Hyenas (5,77M). Melhor lucro seguro: Were Hyenas (3,28M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | Leve (38%) | 5,77M | 3,57M | 290k | 3,28M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (22%) | Leve (26%) | 5,33M | 2,22M | 268k | 1,95M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (49%) | Leve (57%) | 5,98M | 3,00M | 400k | 2,60M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (53%) | Leve (53%) | 5,89M | 2,81M | 418k | 2,39M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (45%) | Leve (48%) | 5,31M | 2,64M | 393k | 2,25M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (179%) | Pesado demais (227%) | 7,03M | 4,10M | 2,65M | 1,45M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (162%) | Pesado demais (169%) | 6,91M | 4,23M | 1,83M | 2,39M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (204%) | Pesado demais (208%) | 6,39M | 4,06M | 2,44M | 1,62M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (313%) | Pesado demais (344%) | 5,33M | 2,93M | 4,57M | -1,64M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -251k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (283%) | Pesado demais (268%) | 5,12M | 4,07M | 3,35M | 722k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 793k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (276%) | Pesado demais (243%) | 4,02M | 2,72M | 2,95M | -226k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 126k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (298%) | Pesado demais (294%) | 4,01M | 2,53M | 3,79M | -1,26M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -198k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (192%) | Pesado (136%) | 3,66M | 591k | 1,32M | -734k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -159k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (336%) | Pesado demais (348%) | 3,22M | 1,72M | 4,68M | -2,96M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -898k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (275%) | Pesado demais (285%) | 3,04M | 1,54M | 3,65M | -2,11M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -395k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Moonsilver Spirit Mask (800: magic level +4, físico 3%, energia 8%) no lugar da Arboreal Crown, com Sanguine Rod, Arboreal Tome, Soulshroud, Soulstrider, Sanguine Galoshes, guardian gems e tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Prison -3 (5,89M). Melhor lucro seguro: Were Hyenas (3,29M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | Leve (49%) | 5,89M | 3,58M | 402k | 3,18M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (37%) | Leve (37%) | 5,77M | 3,57M | 286k | 3,29M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (46%) | Leve (56%) | 6,10M | 3,06M | 395k | 2,67M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | Leve (52%) | 5,91M | 2,82M | 412k | 2,40M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (42%) | Leve (47%) | 5,45M | 2,71M | 388k | 2,32M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (170%) | Pesado demais (223%) | 7,16M | 4,17M | 2,61M | 1,56M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (153%) | Pesado demais (166%) | 7,01M | 4,29M | 1,79M | 2,49M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (194%) | Pesado demais (204%) | 6,50M | 4,12M | 2,40M | 1,72M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (298%) | Pesado demais (340%) | 5,44M | 3,00M | 4,55M | -1,55M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -200k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (269%) | Pesado demais (265%) | 5,23M | 4,16M | 3,33M | 833k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro com puxadas de até 3: 893k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (262%) | Pesado demais (240%) | 4,10M | 2,77M | 2,92M | -146k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 178k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (283%) | Pesado demais (291%) | 4,09M | 2,58M | 3,77M | -1,18M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -150k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (182%) | Pesado (135%) | 3,73M | 602k | 1,30M | -694k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -149k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (319%) | Pesado demais (344%) | 3,28M | 1,75M | 4,65M | -2,90M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; recebe 58% do dano de ice, mas 118% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -852k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (261%) | Pesado demais (281%) | 3,10M | 1,57M | 3,62M | -2,05M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; recebe 65% do dano de ice, mas 113% de earth: um preset de earth (exevo fur tera, exori gran tera, stone shower rune) serve melhor; mais lucro um grupo por vez: -355k/h |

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
