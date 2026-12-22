# Hunts instanciadas do King Aslan: paladin (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um paladin solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos](../game_mechanics_ptbr.md#como-os-números-são-feitos), adaptado para paladin e calibrado com quatro hunts testadas (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o paladin típico aguenta com segurança: 50: 282k (Cyclop Edron); 100: 1,19M (Hero Fortress); 150: 1,85M (Hero Fortress); 200: 2,06M (Hero Fortress); 250: 2,35M (Iksupan); 300: 2,76M (Roshamuul); 400: 4,67M (Asura Mirror); 500: 5,10M (Asura Mirror); 600: 6,77M (Winter Court); 800: 7,58M (Winter Court); 1000: 8,48M (Winter Court).
- **Perigo:** um paladin tem mais ou menos dois terços da vida de um knight. Instâncias que batem forte demais ficam **Difíceis** (a sua vida cai de 40% a 80% na pior rodada, com a cura contada) ou **Mortais**. Elas continuam nas tabelas: mais levels, imbuements de proteção ou um time facilitam. O paladin testado caçou a instância de Heroes mais ou menos nos levels 201 a 227, onde ela aparece como Segura (uns 13%).
- **Posicionamento:** os números contam no máximo 4 monstros colados em você (um meio box encostado numa parede tem 5, um box de canto 3). Kitar (andar com a puxada atrás de você) leva menos dano que qualquer box: use onde uma instância aparece como Difícil.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: Ethereal Barrage (`exori dir moe`, a partir do level 60) > Divine Barrage (`exori dir san`, a partir do 70).
  - O Divine Caldera (`exevo mas san`, a partir do 50, tudo até 3 quadrados de você) no lugar do Divine Barrage com 2+ fica mais ou menos empatado em meio box (testado no 294: 2,5% a mais de Raw XP em hunts de 5 minutos, dentro do ruído). Com 4+ e o Divine Barrage abaixo dele, perdeu 7% no 301.
  - Seis ou mais: Divine Grenade (`exevo tempo mas san`) primeiro, **só a partir do level 300**. A lista de magias do King Aslan mostra ela no level 1, mas a magia também precisa de um estágio Revelation da Roda do Destino (250 pontos num quadrante, mais ou menos level 300); sem isso ela não sai. O paladin testado nunca soltou ela nos levels 201 a 211.
  - Um monstro: Ethereal Spear (`exori con`).
  - Stance: Sharpshooter (`utori con`) ligada: 32% a mais de distance fighting.
  - Cura: `exura` com 90% de vida, `exura gran` com 80%, `exura gran san` com 50%, strong health potion com 50%, great mana potion com 70% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**. Nas hunts testadas essa escada gastou 37% menos potions por kill que `exura san` com 90% e `exura gran san` com 70%, com a mesma cura: o `exura` é o que mais cura por mana.
  - Kitando com a puxada espalhada: o Caldera só alcança o que está colado em você; o Divine Barrage, solto no alvo, alcança a puxada.
- **Flechas:** um tiro a cada 2 segundos, a hunt inteira (1.800 por hora).
  - Abaixo do level 150: burst arrows. Elas são conjuradas (`exevo con flam`), então não custam gold aqui. O Hunt Analyser ainda dá preço a elas (uns 36k por hora), então os supplies dele mostram mais que este guia.
  - A partir do level 150: diamond arrows, 130 gold cada nos NPCs: 234k por hora no Supplies/h. Elas batem mais forte e acertam 21 quadrados em volta do alvo em vez de 9, então as kills saem mais rápido e você leva menos dano por kill. Na instância de Heroes no 214 elas dão **uns 19% a mais de Raw XP** (1,91M contra 1,61M por hora) com **uns 75k a menos de lucro por hora** (232k contra 305k, com o loot das hunts testadas, abaixo do 2× das tabelas). As hunts testadas concordam: 1.659 e 2.057 kills por hora com diamond arrows contra 1.385 com burst arrows, e um pouco menos de lucro em preço de NPC (uns 270k contra 295k por hora, com as burst arrows de graça).
- **Sem imbuements nos números** (como nas hunts testadas). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP.
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o guia separa cada kill em luta e andar + lootear. Em oito hunts testadas de Heroes (levels mais ou menos 201 a 330), as lutas reais foram 1,87 vezes mais rápidas que as do modelo perto do level 220 e 2,36 vezes a partir do 300 (linha reta entre os dois, fixo fora disso: equipamento, Wheel e macros somam dano que o modelo não acompanha), e andar + lootear leva 0,5 segundo por kill (loot em área, instância privada cheia; o modelo conta uns 2,7). Então instâncias com lutas longas (monstros com muita vida) ganham menos que as lutas curtas dos Heroes. Só hunts de Heroes não separam as duas coisas, então o 0,5 é o valor que melhor serve às hunts das cinco vocações. Kills, XP, loot e supplies por hora seguem isso, até onde o respawn deixa; as oito hunts ficam a até 11% do guia. O modelo também gastou mais potions por kill que as hunts com a cura acima: 242 gold contra 139 com burst arrows, uns 166 contra 80 com diamond arrows nos levels 214 a 225 e 138 contra 77 no 301. Então as potions caem para 57% abaixo do level 150 e para 52% a partir do 150.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Os números deste guia
Como o modelo funciona: [Mecânicas do jogo](../game_mechanics_ptbr.md#como-os-números-são-feitos). O que este guia acrescenta:

- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é um paladin típico: distance fighting na curva de skill dos guias públicos (97 no 200, 107 no 600, 115 no 1000), magic level 30 no 200, depois mais ou menos um level a cada 50 (35 no 400, 45 no 1000), o equipamento de paladin das estimativas públicas, a vida da Roda do Destino, um rift bow com burst arrows (diamond arrows a partir do 150) e nenhum imbuement (como nas hunts testadas). O paladin testado tinha distance 90 e magic level 23 por volta do 201, abaixo dessa curva. O dano das magias usa as fórmulas do Canary (o King Aslan roda em Canary); os Barrages, novos demais para o Canary, usam o base power do TibiaWiki do mesmo jeito, o que bateu com o medidor de dano do paladin testado (Ethereal Barrage uns 44% do dano, flechas 37%, Divine Barrage 17%). O Divine Caldera (a comparação acima) usa o base power do TibiaWiki (150) do mesmo jeito; a fórmula do próprio Canary para o Caldera fica mais fraca do que as hunts testadas mostraram. Sem augments de magia da Roda. Magias de área acertam a puxada toda; as burst arrows acertam mais ou menos metade dos outros monstros em volta, as diamond arrows quase todos.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) com 10 monstros (ou quantos os spawns deixam juntar) em você (4 no corpo a corpo, o resto à distância, na mistura de sempre da instância): cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura gran san`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida (no máximo 4 monstros colados em você: um meio box encostado numa parede tem 5, um box de canto 3). **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- **Contínuo** é o dano que você toma por hora comparado com a sua magia de cura mais forte usada a cada segundo (100%: ela cura sem parar só para acompanhar; acima disso, as potions cobrem o resto). **Leve** é até 75%, **Pesado** até 150%, **Pesado demais** acima: nem a magia e uma potion por segundo dão conta direito.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O paladin típico não tem nenhuma das defesas de fim de jogo (perks da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level mais ou menos 201 a 206, distance 90, magic level 23, 9,9 minutos, dezembro de 2026: 240 kills (Hero 100, Vicious Squire 76, Renegade Knight 37, Vile Grandmaster 25, Lich 2) = 1.452 por hora, **1,65M de Raw XP por hora** (os kills vezes a experiência do TibiaWiki), 356k de supplies (os do Hunt Analyser, com as burst arrows) e 536k de cura por hora; o loot valeu uns 420k por hora em preço de NPC. A cura então: `exura san` com 90%, `exura gran san` com 70%. Meio box, sem imbuements, burst arrows, Sharpshooter ligada. Medidor de dano: Ethereal Barrage 46%, flechas 36%, Divine Barrage 18%, Divine Grenade nunca.
- **Hero Fortress de novo**, o mesmo paladin logo depois, level mais ou menos 206 a 211, 10,8 minutos, com a escada de cura acima: 249 kills (Hero 102, Vicious Squire 77, Renegade Knight 44, Vile Grandmaster 24, Lich 2) = 1.385 por hora, **1,57M de Raw XP por hora**, 229k de supplies (uns 36k deles em burst arrows) e 539k de cura por hora: a mesma cura com 37% menos potions por kill. O loot valeu uns 490k por hora em preço de NPC. O modelo antes da calibração, no 208: 547 kills por hora e 242 gold de potions por kill (a hunt: 139). Ela define o corte nas potions com burst arrows.
- **Hero Fortress com diamond arrows**, o mesmo paladin mais tarde, level mais ou menos 211 a 218, 15,1 minutos, o mesmo macro e a mesma cura: 418 kills (Hero 174, Vicious Squire 145, Renegade Knight 59, Vile Grandmaster 36, Lich 4) = 1.659 por hora, **1,86M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 353k de supplies (uns 234k deles em diamond arrows) e 421k de cura por hora: 34% menos cura por kill que com burst arrows. O loot valeu uns 650k por hora em preço de NPC. O modelo antes da calibração, no 214: 649 kills por hora e 168 gold de potions por kill (a hunt: 72).
- **Hero Fortress com foco total**, o mesmo paladin depois de outra hunt de 15 minutos (os números dela se perderam), level mais ou menos 225 a 227, 6,3 minutos, o mesmo setup: 216 kills (Hero 84, Vicious Squire 81, Renegade Knight 31, Vile Grandmaster 18, Lich 2) = 2.057 por hora, **2,28M de Raw XP por hora** (exatamente os kills vezes a experiência do TibiaWiki), 432k de supplies (uns 234k deles em diamond arrows) e 501k de cura por hora; o loot valeu uns 636k por hora em preço de NPC. O modelo antes da calibração, no 225: 655 kills por hora e 164 gold de potions por kill (a hunt: 96). As quatro hunts, cada uma pesando pelo seu tempo, definem o ponto do level 210 do ritmo, 2,7 (esta sozinha: 3,1); as duas hunts com diamond definem o corte nas potions com diamond arrows. O loot das quatro hunts foi 1,2, 1,4, 1,6 e 1,3 vez o valor nas taxas de drop do Global (as hunts do sorcerer: 1,6 e 2,0, a do knight: 2,0): itens raros de crown balançam uma amostra curta, então o guia mantém o 2× do King Aslan.
- **Hero Fortress nos levels 294 e 301** (distance 99, 104 com equipamento; magic level 26 a 27), 9 de dezembro, diamond arrows, meio box: no 294, Ethereal Barrage e depois Divine Barrage com 2+, 5,1 minutos, 2.338 kills e **2,62M de Raw XP por hora**; Ethereal Barrage e depois Divine Caldera com 2+, 5,1 minutos, 2.404 kills e **2,69M** (cura de 501k contra 448k por hora). No 301, os dois Barrages com 2+ (o macro acima), 10,5 minutos: 426 kills (Hero 177, Vicious Squire 148, Renegade Knight 61, Vile Grandmaster 36, Lich 4) = 2.446 por hora, **2,74M de Raw XP por hora**, 422k de supplies (uns 234k deles em diamond arrows) e 450k de cura por hora, loot de uns 1,1M por hora em preço de NPC; Caldera com 4+ e Divine Barrage com 2+ abaixo dele, 11,4 minutos: 2.295 kills e 2,56M de Raw XP por hora, 196 de supplies por kill contra 172. O modelo antes da calibração, no 301: 712 kills por hora e 138 gold de potions por kill (a hunt: 77); com o Caldera no lugar do Divine Barrage, 714. A hunt do 301 com os dois Barrages define o ponto do level 300.
- Para comparar, na mesma instância um knight level 235 fez 1.526 kills e 1,70M de Raw XP por hora (234k de supplies), e um sorcerer level 214 a 225 uns 1.700 kills e 1,9M de Raw XP por hora (81k de supplies): os outros guias.

## Levels 50–100

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Composite Hornbow (50: ataque +2, acerto +2, 3 slots; 25k+), depois Mycological Bow (105: ataque +4, acerto +4; 35–100k); Paladin Armor, Yalahari Leg Piece (80: distance +2, morte 5%), Zaoan Helmet, Guardian Boots (70) ou Draken Boots (80: speed +15), Gearwheel Chain (75), Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Bow ou Elvish Bow, Paladin Armor, Zaoan Legs, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impacto:** Bow para Composite Hornbow dá uns +7% de dano no auto attack no level 80 (distance 76, Burst Arrows); Mycological Bow uns +13% no 100. Yalahari Leg Piece soma uns +2,4%.

Melhor XP segura: Cyclop Edron (282k). Melhor lucro seguro: Cyclop Edron (65k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (33%) | Leve (69%) | 282k | 86k | 21k | 65k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (66%) | Pesado (111%) | 468k | 240k | 35k | 205k | 4,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Difícil (48%) | Leve (69%) | 425k | 305k | 23k | 282k | 3,5 | Stonerefiner 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (594%) | Pesado demais (1062%) | 657k | 406k | 684k | -277k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -191k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Mortal (155%) | Pesado demais (235%) | 339k | 0 | 93k | -93k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -36k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Mortal (104%) | Pesado demais (286%) | 272k | 143k | 135k | 8k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; mais lucro um grupo por vez: 36k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Composite Hornbow (50: ataque +2, acerto +2, 3 slots; 25k+), depois Mycological Bow (105: ataque +4, acerto +4; 35–100k); Paladin Armor, Yalahari Leg Piece (80: distance +2, morte 5%), Zaoan Helmet, Guardian Boots (70) ou Draken Boots (80: speed +15), Gearwheel Chain (75), Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Bow ou Elvish Bow, Paladin Armor, Zaoan Legs, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impacto:** Bow para Composite Hornbow dá uns +7% de dano no auto attack no level 80 (distance 76, Burst Arrows); Mycological Bow uns +13% no 100. Yalahari Leg Piece soma uns +2,4%.

Melhor XP segura: Hero Fortress (1,19M). Melhor lucro seguro: Stonerefiner (464k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (30%) | Leve (39%) | 1,19M | 628k | 201k | 428k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (20%) | Leve (16%) | 930k | 477k | 138k | 339k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (16%) | Leve (8%) | 793k | 570k | 109k | 460k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (11%) | Leve (7%) | 483k | 147k | 110k | 37k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (49%) | Leve (43%) | 1,04M | 0 | 260k | -260k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -38k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (278%) | Pesado demais (173%) | 2,33M | 1,44M | 449k | 993k | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Gazer Spectre](https://tibiamaps.io/map#32684,32657,8:2) | 50 | Mortal (218%) | Pesado demais (183%) | 218k | 115k | 532k | -417k | 2,2 | Gazer Spectre 100%; recebe só 28% do dano físico e holy: as kills demoram mais; mais lucro um grupo por vez: -394k/h |

## Levels 150–200

**Gear**

- **Realista:** Rift Bow (120: ataque +5, acerto +3, 3 slots; ~45k) com Diamond Arrows a partir do 150; Depth Lorica (150: distance +3, morte 5%, 2 slots) ou Prismatic Armor (120: físico 5%, speed +15), Prismatic Legs (150: distance +2, físico 3%), Zaoan Helmet, Dark Whispers (180: distance +2, 2 slots) quando achar, Guardian ou Draken Boots, Foxtail Amulet (100: físico 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), missão The Curse Spreads), Butterfly Ring.
- **Barato:** fique com o Mycological Bow, Paladin Armor e Yalahari Leg Piece; Burst Arrows em vez de Diamond.
- **Impacto:** a flecha é o que mais pesa. Diamond Arrows (ataque 37, acertam os 21 sqm em volta do alvo) dão uns +16% de Raw XP/h sobre Burst Arrows (ataque 27, 3x3) na Quara Grotto no 150 e +17% no Forbidden Temple no 200. Mycological Bow para Rift Bow é só uns +2%; o distance +3 da Depth Lorica soma uns +3,2%.

Melhor XP segura: Hero Fortress (1,85M). Melhor lucro seguro: Hero Fortress (587k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (19%) | Leve (26%) | 1,85M | 977k | 390k | 587k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (28%) | Leve (33%) | 1,42M | 0 | 427k | -427k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -266k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (21%) | Leve (27%) | 1,30M | 636k | 375k | 260k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (13%) | Leve (11%) | 1,19M | 608k | 336k | 272k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (10%) | Leve (6%) | 1,06M | 764k | 315k | 449k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (7%) | Leve (5%) | 653k | 199k | 314k | -115k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (119%) | Leve (70%) | 2,17M | 1,65M | 489k | 1,16M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (195%) | Pesado (92%) | 990k | 534k | 462k | 72k | 3,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (264%) | Pesado demais (240%) | 293k | 88k | 990k | -902k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Burster Spectre 100%; recebe só 15% do dano físico e holy: as kills demoram mais; mais lucro um grupo por vez: -677k/h |

## Levels 200–250

**Gear**

- **Realista:** Living Vine Bow (220: ataque +5, acerto +5, distance +1) ou Bow of Cataclysm (250: ataque +6, distance +1), depois Lion Longbow (270: ataque +6, acerto +6, distance +1, gelo 5%); Depth Lorica, Lion Spangenhelm (230: distance +2, físico 3%, 2 slots), Prismatic Legs, Winged Boots (220: distance +1, speed +15, terra 7%), Foxtail Amulet, Butterfly Ring.
- **Barato:** Rift Bow, Prismatic Armor, Prismatic Legs, Zaoan Helmet, Guardian Boots, Foxtail Amulet.
- **Impacto:** Rift Bow para Lion Longbow dá uns +3% de dano no auto attack no level 250 (distance 98, Diamond Arrows); Lion Spangenhelm e Winged Boots somam distance +3 (uns +2,7%), que também sobe o Ethereal Barrage e o exori con.

Melhor XP segura: Hero Fortress (2,06M). Melhor lucro seguro: Hero Fortress (701k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (14%) | Leve (21%) | 2,06M | 1,09M | 386k | 701k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (21%) | Leve (27%) | 1,86M | 0 | 452k | -452k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -266k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | Leve (22%) | 1,39M | 678k | 362k | 316k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (10%) | Leve (9%) | 1,20M | 615k | 333k | 283k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (8%) | Leve (4%) | 1,04M | 747k | 312k | 435k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (5%) | Leve (3%) | 644k | 196k | 303k | -106k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (86%) | Leve (59%) | 2,47M | 1,88M | 486k | 1,39M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (143%) | Pesado (79%) | 1,19M | 644k | 464k | 180k | 3,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Burster Spectre](https://tibiamaps.io/map#33087,32307,8:2) | 150 | Mortal (195%) | Pesado demais (204%) | 482k | 145k | 923k | -778k | 3,9 | Burster Spectre 100%; recebe só 15% do dano físico e holy: as kills demoram mais; mais lucro um grupo por vez: -631k/h |

## Levels 250–300

**Gear**

- **Realista:** Living Vine Bow (220: ataque +5, acerto +5, distance +1) ou Bow of Cataclysm (250: ataque +6, distance +1), depois Lion Longbow (270: ataque +6, acerto +6, distance +1, gelo 5%); Depth Lorica, Lion Spangenhelm (230: distance +2, físico 3%, 2 slots), Prismatic Legs, Winged Boots (220: distance +1, speed +15, terra 7%), Foxtail Amulet, Butterfly Ring.
- **Barato:** Rift Bow, Prismatic Armor, Prismatic Legs, Zaoan Helmet, Guardian Boots, Foxtail Amulet.
- **Impacto:** Rift Bow para Lion Longbow dá uns +3% de dano no auto attack no level 250 (distance 98, Diamond Arrows); Lion Spangenhelm e Winged Boots somam distance +3 (uns +2,7%), que também sobe o Ethereal Barrage e o exori con.

Melhor XP segura: Iksupan (2,35M). Melhor lucro seguro: Iksupan (1,42M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (21%) | Leve (24%) | 2,35M | 1,83M | 408k | 1,42M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | Leve (21%) | 2,26M | 1,19M | 391k | 802k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (37%) | Leve (69%) | 2,22M | 1,45M | 540k | 905k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (17%) | Leve (28%) | 1,68M | 0 | 426k | -426k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -269k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (12%) | Leve (21%) | 1,54M | 750k | 364k | 386k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (8%) | Leve (8%) | 1,32M | 676k | 341k | 335k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (53%) | Leve (56%) | 3,58M | 1,49M | 478k | 1,01M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (67%) | Leve (60%) | 2,85M | 2,17M | 504k | 1,66M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (67%) | Pesado (76%) | 2,28M | 1,37M | 551k | 818k | 3,1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (57%) | Leve (52%) | 1,68M | 1,07M | 439k | 635k | 1,7 | Fury 100% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (198%) | Pesado demais (198%) | 4,86M | 1,94M | 891k | 1,05M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (101%) | Pesado (131%) | 4,34M | 2,15M | 662k | 1,48M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Mortal (96%) | Pesado (97%) | 3,64M | 2,22M | 561k | 1,66M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (111%) | Pesado (133%) | 2,84M | 957k | 700k | 257k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (103%) | Pesado (99%) | 2,81M | 1,40M | 600k | 796k | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (112%) | Pesado (130%) | 2,23M | 1,07M | 697k | 371k | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (199%) | Pesado demais (172%) | 2,14M | 1,08M | 751k | 329k | 3,1 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (127%) | Pesado (119%) | 1,93M | 864k | 614k | 250k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Mortal (89%) | Pesado (117%) | 904k | 425k | 647k | -223k | 2,9 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 21%; recebe só 41% do dano físico e holy: as kills demoram mais |

## Levels 300–350

**Gear**

- **Realista:** Falcon Bow (300: ataque +6, acerto +5, distance +2, fogo 5%) quando der, Falcon Coif (300: distance +2, físico 3%, fogo 10%, 2 slots), Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Barato:** Lion Longbow (fica perto do Falcon Bow), Depth Lorica, Lion Spangenhelm, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** Lion Longbow para Falcon Bow é só distance +1, uns +0,6% no level 350; gaste antes em Precision e Strike.

Melhor XP segura: Roshamuul (2,76M). Melhor lucro seguro: Iksupan (1,71M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (30%) | Leve (75%) | 2,76M | 1,79M | 580k | 1,21M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (18%) | Leve (25%) | 2,74M | 2,14M | 422k | 1,71M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | Leve (21%) | 2,61M | 1,37M | 407k | 967k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (14%) | Leve (29%) | 2,52M | 0 | 500k | -500k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -275k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (15%) | Leve (21%) | 1,80M | 793k | 350k | 442k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (7%) | Leve (8%) | 1,42M | 728k | 347k | 381k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (79%) | Pesado (104%) | 4,42M | 2,69M | 599k | 2,09M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (44%) | Leve (59%) | 4,18M | 1,74M | 504k | 1,24M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (56%) | Leve (62%) | 3,31M | 2,52M | 531k | 1,99M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (55%) | Pesado (82%) | 2,81M | 1,68M | 593k | 1,09M | 3,1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (47%) | Leve (58%) | 2,07M | 1,32M | 469k | 856k | 1,7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (74%) | Pesado (126%) | 1,23M | 576k | 696k | -120k | 2,9 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 21%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (165%) | Pesado demais (211%) | 5,86M | 2,34M | 922k | 1,42M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Mortal (83%) | Pesado (141%) | 5,26M | 2,60M | 712k | 1,89M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (92%) | Pesado (144%) | 3,48M | 1,17M | 763k | 411k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Mortal (86%) | Pesado (107%) | 3,42M | 1,70M | 646k | 1,05M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (93%) | Pesado (140%) | 2,73M | 1,31M | 757k | 551k | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (166%) | Pesado demais (188%) | 2,70M | 1,37M | 817k | 550k | 3,1 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (105%) | Pesado (130%) | 2,38M | 1,07M | 664k | 405k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 350–400

**Gear**

- **Realista:** Falcon Bow (300: ataque +6, acerto +5, distance +2, fogo 5%) quando der, Falcon Coif (300: distance +2, físico 3%, fogo 10%, 2 slots), Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Barato:** Lion Longbow (fica perto do Falcon Bow), Depth Lorica, Lion Spangenhelm, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** Lion Longbow para Falcon Bow é só distance +1, uns +0,6% no level 350; gaste antes em Precision e Strike.

Melhor XP segura: Asura Mirror (4,50M). Melhor lucro seguro: Iksupan (1,74M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (37%) | Leve (57%) | 4,50M | 1,88M | 505k | 1,37M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (25%) | Leve (71%) | 2,93M | 1,91M | 575k | 1,33M | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (15%) | Leve (23%) | 2,77M | 2,16M | 416k | 1,74M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (12%) | Leve (29%) | 2,74M | 0 | 498k | -498k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -274k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (8%) | Leve (20%) | 2,65M | 1,40M | 402k | 998k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (39%) | Leve (53%) | 2,10M | 1,34M | 461k | 879k | 1,7 | Fury 100% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (71%) | Pesado (133%) | 5,55M | 2,75M | 706k | 2,04M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (74%) | Pesado (99%) | 5,23M | 3,23M | 627k | 2,61M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (68%) | Pesado (99%) | 4,69M | 2,85M | 597k | 2,26M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (79%) | Pesado (137%) | 3,68M | 1,24M | 758k | 483k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (73%) | Pesado (102%) | 3,64M | 1,81M | 644k | 1,16M | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (47%) | Leve (58%) | 3,45M | 2,62M | 520k | 2,10M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (47%) | Pesado (80%) | 3,04M | 1,82M | 595k | 1,23M | 3,1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (79%) | Pesado (134%) | 2,91M | 1,40M | 754k | 643k | 2,9 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (80%) | Pesado (83%) | 1,89M | 1,02M | 518k | 502k | 3,5 | Ripper Spectre 59%, Arachnophobica 41% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (63%) | Pesado (121%) | 1,33M | 626k | 695k | -69k | 2,9 | Gazer Spectre 38%, Ripper Spectre 24%, Burster Spectre 21%; recebe só 41% do dano físico e holy: as kills demoram mais |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (141%) | Pesado demais (201%) | 6,21M | 2,48M | 902k | 1,58M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (142%) | Pesado demais (180%) | 2,87M | 1,45M | 814k | 639k | 3,1 | Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe só 59% do dano físico e holy: as kills demoram mais |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (90%) | Pesado (125%) | 2,56M | 1,15M | 665k | 484k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20% |

## Levels 400–450

**Gear**

- **Realista:** as peças Falcon (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, físico 7%) conforme o gold deixa; Depth Lorica ou Gnome Armor (200: distance +3, energia 8%, físico 4%), Winged Boots, Foxtail Amulet. Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de distance e proteção a mais é lucro.

Melhor XP segura: Asura Mirror (4,67M). Melhor lucro seguro: Iksupan (1,75M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (32%) | Leve (54%) | 4,67M | 1,95M | 501k | 1,45M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (62%) | Pesado (128%) | 5,83M | 2,89M | 705k | 2,18M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (64%) | Pesado (96%) | 5,50M | 3,41M | 620k | 2,79M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (59%) | Pesado (95%) | 4,91M | 2,99M | 596k | 2,39M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (65%) | Pesado (110%) | 4,65M | 2,34M | 654k | 1,68M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (77%) | Pesado (112%) | 4,65M | 2,22M | 688k | 1,53M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (68%) | Pesado (132%) | 3,86M | 1,30M | 756k | 546k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (58%) | Pesado (119%) | 3,72M | 2,25M | 647k | 1,60M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (70%) | Pesado (121%) | 2,96M | 2,02M | 710k | 1,31M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (67%) | Pesado (88%) | 2,17M | 1,31M | 584k | 727k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (101%) | Pesado demais (151%) | 5,61M | 3,33M | 792k | 2,54M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (119%) | Pesado demais (176%) | 3,76M | 2,16M | 829k | 1,34M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Mortal (90%) | Pesado demais (153%) | 3,64M | 2,03M | 779k | 1,25M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (103%) | Pesado demais (213%) | 3,14M | 1,79M | 954k | 839k | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (114%) | Pesado demais (183%) | 3,11M | 2,04M | 868k | 1,17M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (94%) | Pesado (135%) | 3,00M | 1,85M | 692k | 1,15M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (99%) | Pesado (114%) | 2,26M | 1,36M | 640k | 724k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realista:** as peças Falcon (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, físico 7%) conforme o gold deixa; Depth Lorica ou Gnome Armor (200: distance +3, energia 8%, físico 4%), Winged Boots, Foxtail Amulet. Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de distance e proteção a mais é lucro.

Melhor XP segura: Asura Mirror (4,76M). Melhor lucro seguro: Were Lions (2,25M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (28%) | Leve (51%) | 4,76M | 1,98M | 499k | 1,48M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (54%) | Pesado (122%) | 6,02M | 2,98M | 700k | 2,28M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | Pesado (89%) | 5,50M | 3,41M | 610k | 2,80M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (52%) | Pesado (94%) | 5,14M | 3,13M | 604k | 2,53M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (57%) | Pesado (106%) | 4,86M | 2,44M | 652k | 1,79M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (68%) | Pesado (107%) | 4,85M | 2,31M | 685k | 1,63M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (60%) | Pesado (128%) | 4,09M | 1,38M | 758k | 619k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (51%) | Pesado (114%) | 3,89M | 2,35M | 646k | 1,70M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (80%) | Pesado (147%) | 3,81M | 2,12M | 777k | 1,35M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (62%) | Pesado (116%) | 3,11M | 2,12M | 709k | 1,41M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (59%) | Pesado (86%) | 2,30M | 1,39M | 588k | 800k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Mortal (89%) | Pesado (144%) | 5,82M | 3,45M | 788k | 2,67M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (105%) | Pesado demais (170%) | 3,96M | 2,28M | 831k | 1,45M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (91%) | Pesado demais (205%) | 3,31M | 1,89M | 931k | 958k | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (101%) | Pesado demais (176%) | 3,25M | 2,13M | 866k | 1,26M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Mortal (84%) | Pesado (130%) | 3,13M | 1,93M | 689k | 1,24M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Mortal (88%) | Pesado (109%) | 2,37M | 1,43M | 639k | 791k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realista:** as peças Falcon (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, físico 7%) conforme o gold deixa; Depth Lorica ou Gnome Armor (200: distance +3, energia 8%, físico 4%), Winged Boots, Foxtail Amulet. Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de distance e proteção a mais é lucro.

Melhor XP segura: Asura Mirror (5,10M). Melhor lucro seguro: Were Lions (2,40M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (24%) | Leve (51%) | 5,10M | 2,13M | 499k | 1,63M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (48%) | Pesado (117%) | 6,31M | 3,12M | 695k | 2,43M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (80%) | Pesado (139%) | 6,09M | 3,61M | 785k | 2,82M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (50%) | Pesado (83%) | 5,59M | 3,46M | 604k | 2,85M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (46%) | Pesado (87%) | 5,33M | 3,24M | 592k | 2,65M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (61%) | Pesado (103%) | 5,07M | 2,42M | 683k | 1,73M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (51%) | Pesado (102%) | 5,07M | 2,54M | 650k | 1,89M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (54%) | Pesado (124%) | 4,31M | 1,45M | 759k | 694k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (46%) | Pesado (110%) | 4,06M | 2,45M | 645k | 1,81M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (71%) | Pesado (141%) | 3,98M | 2,22M | 775k | 1,44M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (75%) | Pesado (125%) | 3,30M | 2,03M | 689k | 1,34M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (55%) | Pesado (113%) | 3,28M | 2,24M | 711k | 1,53M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (79%) | Pesado (106%) | 2,50M | 1,51M | 640k | 866k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (53%) | Pesado (82%) | 2,41M | 1,45M | 587k | 867k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (94%) | Pesado demais (164%) | 4,14M | 2,38M | 828k | 1,55M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Mortal (82%) | Pesado demais (198%) | 3,49M | 1,99M | 928k | 1,06M | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (91%) | Pesado demais (170%) | 3,41M | 2,23M | 864k | 1,37M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realista:** as peças Falcon (Falcon Bow, Falcon Coif, Falcon Greaves: distance +3, físico 7%) conforme o gold deixa; Depth Lorica ou Gnome Armor (200: distance +3, energia 8%, físico 4%), Winged Boots, Foxtail Amulet. Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Bow, Falcon Coif, Depth Lorica, Prismatic Legs, Winged Boots, Foxtail Amulet, Butterfly Ring.
- **Impacto:** os números aqui contam com a armadura da faixa 200, então cada ponto de distance e proteção a mais é lucro.

Melhor XP segura: Asura Mirror (5,14M). Melhor lucro seguro: Were Lions (2,49M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (22%) | Leve (47%) | 5,14M | 2,14M | 496k | 1,65M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (44%) | Pesado (112%) | 6,52M | 3,23M | 694k | 2,53M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (72%) | Pesado (133%) | 6,32M | 3,75M | 782k | 2,96M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (45%) | Pesado (79%) | 5,72M | 3,54M | 600k | 2,94M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (41%) | Pesado (84%) | 5,57M | 3,39M | 591k | 2,80M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (46%) | Pesado (99%) | 5,31M | 2,67M | 650k | 2,02M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (55%) | Pesado (99%) | 5,28M | 2,51M | 681k | 1,83M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (49%) | Pesado (117%) | 4,37M | 1,47M | 749k | 723k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (41%) | Pesado (106%) | 4,23M | 2,56M | 644k | 1,91M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (64%) | Pesado (137%) | 4,15M | 2,31M | 774k | 1,54M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (74%) | Pesado demais (192%) | 3,65M | 2,09M | 928k | 1,16M | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (68%) | Pesado (121%) | 3,44M | 2,12M | 690k | 1,43M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (50%) | Pesado (108%) | 3,40M | 2,32M | 707k | 1,61M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (71%) | Pesado (102%) | 2,62M | 1,58M | 641k | 937k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (47%) | Pesado (80%) | 2,51M | 1,52M | 588k | 929k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (85%) | Pesado demais (159%) | 4,34M | 2,50M | 830k | 1,67M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (82%) | Pesado demais (163%) | 3,52M | 2,31M | 860k | 1,45M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Winter Court (6,77M). Melhor lucro seguro: Prison -3 (2,92M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | Pesado (108%) | 6,77M | 3,35M | 691k | 2,66M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (38%) | Pesado (81%) | 5,77M | 3,51M | 589k | 2,92M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (20%) | Leve (46%) | 5,33M | 2,22M | 491k | 1,73M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (37%) | Pesado (103%) | 4,40M | 2,66M | 644k | 2,02M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (66%) | Pesado (128%) | 6,53M | 3,87M | 777k | 3,09M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (41%) | Pesado (76%) | 5,86M | 3,63M | 597k | 3,03M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (50%) | Pesado (96%) | 5,47M | 2,61M | 679k | 1,93M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (42%) | Pesado (94%) | 5,44M | 2,73M | 644k | 2,08M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (44%) | Pesado (115%) | 4,60M | 1,55M | 752k | 799k | 3,0 | Sphinx 56%, Crypt Warden 44% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (78%) | Pesado demais (154%) | 4,51M | 2,60M | 829k | 1,77M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (59%) | Pesado (132%) | 4,28M | 2,39M | 771k | 1,62M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (67%) | Pesado demais (186%) | 3,82M | 2,18M | 928k | 1,26M | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (75%) | Pesado demais (157%) | 3,66M | 2,40M | 859k | 1,54M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (62%) | Pesado (116%) | 3,55M | 2,18M | 687k | 1,50M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (45%) | Pesado (105%) | 3,54M | 2,42M | 706k | 1,71M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (65%) | Pesado (99%) | 2,72M | 1,64M | 640k | 999k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (43%) | Pesado (78%) | 2,64M | 1,59M | 590k | 1,00M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Winter Court (6,99M). Melhor lucro seguro: Were Hyenas (3,29M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | Pesado (104%) | 6,99M | 3,46M | 688k | 2,77M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (38%) | Pesado (76%) | 6,27M | 3,88M | 594k | 3,29M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (34%) | Pesado (78%) | 5,94M | 3,61M | 586k | 3,03M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (38%) | Pesado (91%) | 5,68M | 2,85M | 644k | 2,21M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (18%) | Leve (44%) | 5,52M | 2,30M | 491k | 1,81M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (34%) | Pesado (100%) | 4,59M | 2,77M | 644k | 2,13M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (39%) | Leve (75%) | 2,74M | 1,66M | 591k | 1,07M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (74%) | Pesado demais (155%) | 7,68M | 3,07M | 850k | 2,22M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (60%) | Pesado (124%) | 6,77M | 4,02M | 776k | 3,24M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (46%) | Pesado (92%) | 5,68M | 2,70M | 677k | 2,03M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (71%) | Pesado (149%) | 4,70M | 2,71M | 829k | 1,88M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (54%) | Pesado (128%) | 4,48M | 2,50M | 772k | 1,73M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (62%) | Pesado demais (180%) | 4,00M | 2,29M | 929k | 1,36M | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (69%) | Pesado demais (152%) | 3,80M | 2,49M | 856k | 1,63M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (41%) | Pesado (102%) | 3,72M | 2,54M | 707k | 1,83M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (57%) | Pesado (113%) | 3,71M | 2,28M | 687k | 1,59M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (60%) | Pesado (96%) | 2,86M | 1,72M | 643k | 1,08M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Winter Court (7,21M). Melhor lucro seguro: Were Hyenas (3,35M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (34%) | Pesado (103%) | 7,21M | 3,57M | 686k | 2,88M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (35%) | Leve (74%) | 6,36M | 3,93M | 588k | 3,35M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (32%) | Pesado (77%) | 6,11M | 3,72M | 585k | 3,13M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | Pesado (90%) | 5,85M | 2,93M | 644k | 2,29M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (16%) | Leve (43%) | 5,62M | 2,34M | 489k | 1,85M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (32%) | Pesado (98%) | 4,72M | 2,85M | 642k | 2,21M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | Pesado (100%) | 3,80M | 2,59M | 705k | 1,89M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (37%) | Leve (75%) | 2,85M | 1,72M | 591k | 1,13M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (69%) | Pesado demais (153%) | 7,93M | 3,17M | 848k | 2,32M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (56%) | Pesado (121%) | 6,92M | 4,11M | 770k | 3,34M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (43%) | Pesado (91%) | 5,83M | 2,78M | 674k | 2,10M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (66%) | Pesado (147%) | 4,86M | 2,80M | 830k | 1,97M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (50%) | Pesado (126%) | 4,61M | 2,57M | 771k | 1,80M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (57%) | Pesado demais (178%) | 4,14M | 2,36M | 928k | 1,43M | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (64%) | Pesado (150%) | 3,93M | 2,57M | 857k | 1,72M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (52%) | Pesado (112%) | 3,84M | 2,36M | 688k | 1,67M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (55%) | Pesado (95%) | 2,95M | 1,78M | 643k | 1,14M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum).

Melhor XP segura: Winter Court (7,37M). Melhor lucro seguro: Were Hyenas (3,35M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | Pesado (98%) | 7,37M | 3,65M | 680k | 2,97M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (32%) | Leve (69%) | 6,36M | 3,93M | 580k | 3,35M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | Leve (74%) | 6,30M | 3,83M | 583k | 3,25M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (40%) | Pesado (88%) | 6,03M | 2,87M | 674k | 2,20M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (33%) | Pesado (86%) | 6,00M | 3,01M | 639k | 2,37M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (15%) | Leve (41%) | 5,76M | 2,40M | 489k | 1,91M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (29%) | Pesado (95%) | 4,87M | 2,94M | 641k | 2,30M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (35%) | Pesado (97%) | 3,95M | 2,70M | 704k | 1,99M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (34%) | Leve (72%) | 2,94M | 1,77M | 590k | 1,18M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (64%) | Pesado (148%) | 8,20M | 3,28M | 847k | 2,43M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (52%) | Pesado (118%) | 7,17M | 4,26M | 770k | 3,48M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (62%) | Pesado (142%) | 5,01M | 2,88M | 827k | 2,06M | 3,1 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (46%) | Pesado (122%) | 4,77M | 2,66M | 769k | 1,89M | 3,5 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (53%) | Pesado demais (171%) | 4,27M | 2,44M | 924k | 1,51M | 3,8 | Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (59%) | Pesado (145%) | 4,04M | 2,65M | 853k | 1,79M | 3,6 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (49%) | Pesado (107%) | 3,91M | 2,41M | 681k | 1,73M | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (51%) | Pesado (92%) | 3,07M | 1,85M | 643k | 1,21M | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (7,58M). Melhor lucro seguro: Prison -3 (3,39M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (29%) | Pesado (94%) | 7,58M | 3,75M | 679k | 3,07M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (27%) | Leve (72%) | 6,53M | 3,97M | 582k | 3,39M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (30%) | Leve (65%) | 6,40M | 3,96M | 575k | 3,38M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (60%) | Pesado (142%) | 8,37M | 3,34M | 837k | 2,51M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (48%) | Pesado (114%) | 7,41M | 4,39M | 768k | 3,63M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (105%) | Pesado demais (275%) | 7,87M | 4,81M | 1,55M | 3,26M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (101%) | Pesado demais (327%) | 6,60M | 3,85M | 1,85M | 2,00M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (207%) | Pesado demais (571%) | 6,50M | 3,47M | 3,52M | -57k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro com puxadas de até 2: 20k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (172%) | Pesado demais (388%) | 5,90M | 3,99M | 2,26M | 1,73M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (133%) | Pesado demais (349%) | 5,73M | 3,64M | 2,05M | 1,58M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (161%) | Pesado demais (437%) | 5,10M | 2,59M | 2,59M | -6k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro com puxadas de até 2: 110k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (191%) | Pesado demais (485%) | 5,06M | 4,02M | 2,90M | 1,12M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (180%) | Pesado demais (479%) | 5,02M | 3,17M | 2,89M | 274k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (120%) | Pesado demais (225%) | 4,74M | 765k | 1,23M | -462k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -346k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (186%) | Pesado demais (554%) | 4,08M | 2,24M | 3,39M | -1,14M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -418k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (7,86M). Melhor lucro seguro: Prison -3 (3,48M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (27%) | Pesado (92%) | 7,86M | 3,89M | 677k | 3,21M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (25%) | Leve (69%) | 6,66M | 4,06M | 578k | 3,48M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (34%) | Pesado (83%) | 6,44M | 3,07M | 671k | 2,40M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (56%) | Pesado (138%) | 8,70M | 3,48M | 838k | 2,64M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (45%) | Pesado (109%) | 7,58M | 4,50M | 762k | 3,73M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (99%) | Pesado demais (266%) | 8,09M | 4,94M | 1,52M | 3,43M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (95%) | Pesado demais (317%) | 6,82M | 3,97M | 1,82M | 2,15M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (194%) | Pesado demais (553%) | 6,71M | 3,58M | 3,48M | 96k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro com puxadas de até 2: 132k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (161%) | Pesado demais (378%) | 6,12M | 4,14M | 2,24M | 1,90M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (125%) | Pesado demais (338%) | 5,90M | 3,75M | 2,03M | 1,72M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (151%) | Pesado demais (425%) | 5,29M | 2,68M | 2,57M | 111k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro com puxadas de até 2: 204k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (180%) | Pesado demais (471%) | 5,23M | 4,16M | 2,87M | 1,28M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (169%) | Pesado demais (467%) | 5,22M | 3,29M | 2,88M | 413k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (113%) | Pesado demais (219%) | 4,88M | 788k | 1,20M | -415k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -335k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (174%) | Pesado demais (538%) | 4,22M | 2,32M | 3,35M | -1,03M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -377k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (8,16M). Melhor lucro seguro: Prison -3 (3,55M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (25%) | Pesado (90%) | 8,16M | 4,04M | 680k | 3,36M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (24%) | Leve (68%) | 6,78M | 4,12M | 582k | 3,54M | 4,9 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (32%) | Pesado (80%) | 6,59M | 3,14M | 667k | 2,47M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (52%) | Pesado (133%) | 8,84M | 3,53M | 831k | 2,70M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (42%) | Pesado (106%) | 7,76M | 4,61M | 759k | 3,85M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (93%) | Pesado demais (258%) | 8,32M | 5,09M | 1,51M | 3,58M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (89%) | Pesado demais (311%) | 7,10M | 4,14M | 1,83M | 2,31M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (183%) | Pesado demais (540%) | 6,96M | 3,71M | 3,48M | 233k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (152%) | Pesado demais (367%) | 6,32M | 4,28M | 2,23M | 2,05M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (118%) | Pesado demais (328%) | 6,07M | 3,86M | 2,01M | 1,84M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (143%) | Pesado demais (411%) | 5,44M | 2,76M | 2,54M | 216k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro com puxadas de até 2: 288k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (170%) | Pesado demais (459%) | 5,41M | 4,30M | 2,86M | 1,44M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (160%) | Pesado demais (456%) | 5,41M | 3,41M | 2,87M | 541k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (106%) | Pesado demais (213%) | 5,04M | 813k | 1,19M | -382k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -324k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (165%) | Pesado demais (524%) | 4,37M | 2,41M | 3,34M | -934k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -340k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (8,36M). Melhor lucro seguro: True Asura (3,99M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (24%) | Pesado (89%) | 8,36M | 4,14M | 679k | 3,46M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | Pesado (105%) | 8,01M | 4,75M | 759k | 3,99M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (22%) | Leve (65%) | 6,95M | 4,23M | 573k | 3,66M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (30%) | Pesado (79%) | 6,79M | 3,24M | 668k | 2,57M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (50%) | Pesado (130%) | 9,01M | 3,60M | 827k | 2,77M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (88%) | Pesado demais (255%) | 8,58M | 5,24M | 1,50M | 3,74M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Mortal (84%) | Pesado demais (307%) | 7,29M | 4,25M | 1,81M | 2,44M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (174%) | Pesado demais (534%) | 7,17M | 3,82M | 3,46M | 357k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (144%) | Pesado demais (364%) | 6,52M | 4,41M | 2,22M | 2,19M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (112%) | Pesado demais (324%) | 6,25M | 3,97M | 2,00M | 1,97M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (135%) | Pesado demais (407%) | 5,62M | 2,85M | 2,54M | 313k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro com puxadas de até 2: 366k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (161%) | Pesado demais (452%) | 5,56M | 4,42M | 2,84M | 1,58M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (151%) | Pesado demais (449%) | 5,56M | 3,51M | 2,85M | 661k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (101%) | Pesado demais (211%) | 5,19M | 837k | 1,19M | -351k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -314k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (156%) | Pesado demais (520%) | 4,51M | 2,49M | 3,34M | -854k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -311k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Falcon Bow, Falcon Coif, Falcon Greaves, Depth Lorica ou Gnome Armor, Winged Boots, Foxtail Amulet, guardian gems, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Winter Court (8,48M). Melhor lucro seguro: True Asura (4,10M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (22%) | Pesado (85%) | 8,48M | 4,20M | 673k | 3,53M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | Pesado (101%) | 8,19M | 4,86M | 754k | 4,10M | 4,8 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (21%) | Leve (63%) | 7,20M | 4,38M | 572k | 3,81M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (29%) | Pesado (76%) | 6,96M | 3,32M | 665k | 2,65M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (47%) | Pesado (125%) | 9,20M | 3,68M | 819k | 2,86M | 6,2 | Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (80%) | Pesado demais (299%) | 7,52M | 4,38M | 1,79M | 2,59M | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Mortal (84%) | Pesado demais (247%) | 8,78M | 5,37M | 1,46M | 3,90M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (165%) | Pesado demais (517%) | 7,37M | 3,93M | 3,42M | 506k | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (137%) | Pesado demais (353%) | 6,73M | 4,55M | 2,20M | 2,35M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27% |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (106%) | Pesado demais (315%) | 6,44M | 4,09M | 1,98M | 2,11M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23% |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (128%) | Pesado demais (396%) | 5,81M | 2,94M | 2,51M | 430k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro com puxadas de até 2: 459k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (143%) | Pesado demais (438%) | 5,75M | 3,63M | 2,83M | 801k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23% |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (152%) | Pesado demais (440%) | 5,73M | 4,56M | 2,82M | 1,74M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (95%) | Pesado demais (204%) | 5,30M | 855k | 1,16M | -303k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13% |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (148%) | Pesado demais (504%) | 4,65M | 2,56M | 3,30M | -744k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -270k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 100: antes disso o paladin típico não consegue matar os monstros: eles recebem 28% do dano físico e holy.
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias e a lista de magias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, flechas, magias e as mudanças de vocação do 15.25 (Barrages, stances).
- TibiaQA (citando a notícia do 15.25): a área dos Barrages.
- Canary (servidor open-source): spawns, ataques e resistências dos monstros, fórmulas de dano das magias, o requisito da Roda do Divine Grenade.
- tibiamaps.io para os links.
