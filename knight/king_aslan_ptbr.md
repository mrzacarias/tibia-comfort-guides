# Hunts instanciadas do King Aslan: knight (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um knight solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos de knight](../game_mechanics_ptbr.md#como-os-números-são-feitos), calibrado com uma hunt testada (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o knight típico aguenta com segurança: 50: 434k (Stonerefiner); 100: 1,08M (Hero Fortress); 150: 1,40M (Hero Fortress); 200: 1,55M (Hero Fortress); 250: 1,74M (Hero Fortress); 300: 2,88M (Asura Mirror); 400: 3,20M (Asura Mirror); 500: 4,51M (Winter Court); 600: 4,77M (Winter Court); 800: 5,59M (Nagas); 1000: 6,19M (Nagas).
- **Perigo:** algumas instâncias batem mais forte do que o knight típico da faixa aguenta. Elas continuam nas tabelas, marcadas como **Difícil** ou **Mortal**: um set melhor, imbuements de proteção, mais levels ou um time resolvem.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: `exori gran` > `exori scu` > `exori mas`. Abaixo do level 90 (sem `exori gran` ainda) o `exori` entra no lugar. Num A/B testado no level 300 (instância de Heroes), o `exori mas` no terceiro slot matou 11% mais rápido que o `exori min`.
  - Um monstro: `exori ico scu` > `exori gran ico`.
  - Cura: `exura ico` com 90% de vida, `exura gran ico` com 70%, great health potion com 50%, great mana potion com 60% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **O Blood Rage (`utito tempo`) não entra nos números.** Na hunt de Heroes testada ele deu uns **15% a mais de kills e Raw XP** e **uns 25% a mais de lucro** (as lutas acabam antes, então menos magias e mana potions por kill), mas **uns 50% a mais de cura**: você leva 15% a mais de dano. Ligue enquanto a cura estiver confortável; troque para o Protector (`utamo tempo`) quando um box der errado.
- **Espada de duas mãos depois do Combat Mastery (mais ou menos level 300, 250 pontos da Roda no quarto dele).** O Combat Mastery dá 1% de dano a cada 14% de vida que falta no alvo (12% e 10% nos estágios 2 e 3), **dobrado com arma de duas mãos**: uns +7% numa kill em vez de +3,6% no estágio 1, +10% em vez de +5% no estágio 3. Espadas de duas mãos também batem mais forte. Você abre mão do lado do escudo: a redução de dano com pouca vida do Combat Mastery (dobrada com escudo), o Battle Healing (triplicado com escudo), e o Shield Slam (`exori scu`) e o Shield Bash (`exori ico scu`), que precisam de escudo. Macro então: `exori gran` > `exori` > `exori mas` com dois ou mais, `exori gran ico` > `exori ico` com um. Antes do Combat Mastery o escudo é a escolha mais segura. **Os números continuam com espada de uma mão e escudo** (todas as hunts testadas usaram).
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o guia separa cada kill em luta e andar + lootear. Em seis hunts testadas (levels 235 a 330: instância de Heroes e Asura Mirror; tirando o Blood Rage), as lutas reais foram 1,22 vezes mais rápidas que as do modelo perto do level 220 e 1,49 vezes a partir do 300 (linha reta entre os dois, fixo fora disso: equipamento, Wheel e macros somam dano que o modelo não acompanha), e andar + lootear levou só 0,1 segundo por kill (loot em área, instância privada cheia; o modelo conta uns 2,7). Então instâncias com lutas longas (monstros com muita vida) ganham menos que as lutas curtas dos Heroes. Kills, XP, loot e supplies por hora seguem isso, até onde o respawn deixa; as seis hunts ficam a até 3% do guia. Uma hunt de Were Hyenas no 272 foi 1,5 vez mais lenta que isso: todo pull lá tem pior round de 63% ou mais, então ficou de fora. Os supplies por kill caem para 92%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Os números deste guia
Como o modelo funciona: [Mecânicas do jogo](../game_mechanics_ptbr.md#como-os-números-são-feitos). O que este guia acrescenta:

- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é o knight típico dos guias públicos: o equipamento e a curva de skill deles abaixo do level 500, e a partir do 500 um knight 500+ comprado, com espada elemental escolhida para os monstros. Kit: sem imbuements nos números (como nas hunts testadas). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP. Roda do Destino: augment do Groundshaker (cooldown do `exori mas` de 8 para 6 segundos) a partir do 100, Combat Mastery a partir do 300.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) com 10 monstros (ou quantos os spawns deixam juntar) em você (4 no corpo a corpo, o resto à distância, na mistura de sempre da instância): cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura ico`) uma vez por segundo; as potions não entram, então são margem extra. É uma parte da sua vida. **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
- **Contínuo** é o dano que você toma por hora comparado com a sua magia de cura mais forte usada a cada segundo (100%: ela cura sem parar só para acompanhar; acima disso, as potions cobrem o resto). **Leve** é até 75%, **Pesado** até 150%, **Pesado demais** acima: nem a magia e uma potion por segundo dão conta direito.
- Cada faixa mostra as instâncias sugeridas a partir do level dela, mais as 5 melhores Seguras ou Difíceis sugeridas para levels menores (o level do menu é um mínimo sugerido, não um limite), todas no primeiro level da faixa. No fim da faixa o seu personagem está mais forte.
- **A partir do level 400 os números são pessimistas.** O knight típico não tem nenhuma das defesas de fim de jogo (perks de defesa da Roda do Destino, equipamento com tier da Forja, imbuements de proteção, gems completas), então leva muito mais dano que um personagem real e paga isso em potions. Compare as instâncias entre si em vez de confiar no ouro.

## Levels mínimos sugeridos
O level que cada instância mostra no menu é um mínimo sugerido, não um limite: um knight level 235 caçou a instância de Heroes, sugerida a partir do level 50. A primeira faixa do menu diz 0-150; este guia começa no 50, que chega rápido no King Aslan.

- A partir do level 50: Ancient Scarab, Cyclop Edron, Gazer Spectre, Hero Fortress, Ravenous Lava Lurker, Stonerefiner, Were Hyenas.
- A partir do level 150: Burster Spectre, Ripper Spectre, Were Lions, West Oramond.
- A partir do level 250: Asura Mirror, Buried Cathedral, Catacombs, Flimsy, Fury Oramond, Goanna, Iksupan, Kilmaresh, Nagas, Prison -3, Roshamuul, Summer Court, Undead Oramond, Winter Court.
- A partir do level 400: Cobra Bastion, Energy Library, Falcon Bastion, Fire Library, Ice Library, Infernal Seal, Ingol -2, Ingol -3, Jugger Seal, Nimmersatt's Dragons, Plague Seal, Pumin Seal, True Asura, Undead Seal.
- A partir do level 800: Crypt PT, Crypt Solo, Ebb and Flow, Gnomprona Crystal Enigma, Gnomprona Monster Graveyard, Gnomprona Sparkling Pools, Mirrored Nightmare, Rotten Blood - Darklight Core, Rotten Blood - Gloom Pillars, Rotten Blood - Jaded Roots, Rotten Blood - Putrefactory, Rotten Wasteland.

## Hunts testadas
- **Hero Fortress** (a instância de Heroes), level 235, sword 91, 10 minutos, dezembro de 2026: 256 kills (Hero 98, Vicious Squire 95, Renegade Knight 37, Vile Grandmaster 24, Lich 2) = 1.526 por hora, **1,70M de Raw XP por hora** (a Raw XP do Hunt Analyser é exatamente os kills vezes a experiência do TibiaWiki), 234k de supplies e 288k de cura por hora; o loot valeu 124k em preço de NPC nesses 10 minutos (uns 740k por hora; o Hunt Analyser disse 800k com os preços dele). O modelo antes da calibração, no 235: 668 kills, 728k de Raw XP, 110k de supplies por hora. Esta hunt define o ponto do level 235 do ritmo; a faixa de level da instância (0–150) não impediu um knight 235.
- **Hero Fortress com Blood Rage** (`utito tempo`), o mesmo knight logo depois, 10 minutos: 305 kills = 1.760 por hora, **1,96M de Raw XP por hora**, 208k de supplies e 433k de cura por hora; o loot valeu 147k em preço de NPC (uns 845k por hora, lucro de uns 640k contra 510k sem a stance). Raw XP por ponto de cura: 4,5, contra 6,0 sem ela.
- **Hero Fortress no level 300** (sword 97, Combat Mastery e o augment do Groundshaker, Blood Rage ligado), 9 de dezembro, um A/B no terceiro slot (os dois primeiros `exori gran` > `exori`): com `exori min`, 5,4 minutos, 180 kills = 2.019 por hora, **2,24M de Raw XP por hora**, 118 de supplies por kill; com `exori mas`, 6,6 minutos, 246 kills = 2.236 por hora, **2,48M de Raw XP por hora**, 278k de supplies (124 por kill) e 588k de cura por hora. O modelo antes da calibração, no 300: 679 kills por hora e 161 gold de supplies por kill. Sem o Blood Rage (o par do 235 acima: kills / 1,15, supplies por kill x 1,30) esta hunt define o ponto do level 300.

## Levels 50–100

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Crystalline Sword (62; costuma sair barata no market), ou Mystic Blade (60) do Scrapper da [Barbarian Arena Quest](https://tibia.fandom.com/wiki/Barbarian_Arena_Quest); Magic Plate Armor, Zaoan Helmet, Zaoan Legs, Rift Shield, Guardian Boots (70), Gearwheel Chain (75), Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Relic Sword (50), Golden Armor, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impacto:** Blacksteel Sword (42) para Crystalline Sword (47) dá uns +11% de dano no level 80 (sword 76). Zaoan Helmet e Legs tiram 7% do dano físico, ou seja, menos pot de vida.

Melhor XP segura: Stonerefiner (434k). Melhor lucro seguro: Stonerefiner (210k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (32%) | Leve (30%) | 434k | 312k | 107k | 205k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (20%) | Leve (27%) | 319k | 97k | 114k | -16k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (43%) | Pesado (113%) | 505k | 259k | 197k | 61k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (70%) | Pesado demais (172%) | 459k | 242k | 238k | 4k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (428%) | Pesado demais (858%) | 827k | 512k | 745k | -233k | 5,6 | Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -154k/h |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Mortal (106%) | Pesado (128%) | 356k | 0 | 213k | -213k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -64k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

**Gear**

- **De graça:** corda, pá e picareta num item só, da [Secret Service Quest](https://tibia.fandom.com/wiki/Secret_Service_Quest) (a partir do 50, recomendado 60+). Cada cidade dá a sua ferramenta; a de Carlin é a Squeezing Gear of Girlpower: comece com a [Emma, em cima da prisão de Carlin](https://tibiamaps.io/map#32384,31781,6:2). Só um ramo por personagem. A última missão é a difícil: vá em time, ou compre a Technomancer Beard do Black Bert (precisa da [The Thieves Guild Quest](https://tibia.fandom.com/wiki/The_Thieves_Guild_Quest)). No caminho: um Black Knight, bonelords, ghouls, stone golems, dwarf henchmen, mechanical fighters, o Mad Technomancer, demon skeletons e um wyvern.
- **Realista:** Crystalline Sword (62; costuma sair barata no market), ou Mystic Blade (60) do Scrapper da [Barbarian Arena Quest](https://tibia.fandom.com/wiki/Barbarian_Arena_Quest); Magic Plate Armor, Zaoan Helmet, Zaoan Legs, Rift Shield, Guardian Boots (70), Gearwheel Chain (75), Butterfly Ring. Stealth Rings pra Corym Mines.
- **Barato:** Relic Sword (50), Golden Armor, Royal Helmet, Boots of Haste, Platinum Amulet.
- **Impacto:** Blacksteel Sword (42) para Crystalline Sword (47) dá uns +11% de dano no level 80 (sword 76). Zaoan Helmet e Legs tiram 7% do dano físico, ou seja, menos pot de vida.

Melhor XP segura: Hero Fortress (1,08M). Melhor lucro seguro: Stonerefiner (390k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (29%) | Pesado (92%) | 1,08M | 571k | 260k | 311k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (19%) | Leve (59%) | 896k | 459k | 241k | 218k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (13%) | Leve (14%) | 744k | 535k | 158k | 377k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (7%) | Leve (12%) | 542k | 165k | 176k | -10k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Difícil (48%) | Pesado (80%) | 792k | 0 | 291k | -291k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -51k/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (207%) | Pesado demais (555%) | 1,83M | 1,13M | 846k | 286k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

Sem números aqui: Gazer Spectre.

## Levels 150–200

**Gear**

- **Realista:** Shiny Blade (120; barata em servidor novo), Prismatic Armor (120: físico 5%, speed +15), Zaoan Helmet, Zaoan Legs, Prismatic Shield (150: físico 4%, shielding +2), Draken Boots (80: speed +15) ou Guardian Boots, Foxtail Amulet (100: físico 5%; [Grimvale Quest](https://tibia.fandom.com/wiki/Grimvale_Quest), missão The Curse Spreads), Butterfly Ring.
- **Barato:** fique com a Crystalline Sword, Magic Plate Armor, Rift Shield e Gearwheel Chain.
- **Impacto:** Crystalline Sword para Shiny Blade (49, sword +1) dá uns +4% de dano no level 150 (sword 89). Foxtail, Prismatic Armor e Prismatic Shield tiram mais 14% do dano físico: bem menos cura.

Melhor XP segura: Hero Fortress (1,40M). Melhor lucro seguro: Hero Fortress (474k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (17%) | Pesado (76%) | 1,40M | 736k | 262k | 474k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (11%) | Leve (47%) | 1,03M | 526k | 228k | 297k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (32%) | Pesado (90%) | 1,01M | 444k | 203k | 241k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (8%) | Leve (11%) | 850k | 611k | 159k | 451k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (4%) | Leve (9%) | 634k | 193k | 184k | 10k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (29%) | Leve (72%) | 243k | 0 | 58k | -58k | 1,9 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -29k/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Mortal (93%) | Pesado demais (216%) | 1,34M | 1,02M | 456k | 564k | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (146%) | Pesado demais (298%) | 573k | 309k | 522k | -213k | 3,5 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -113k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

**Gear**

- **Realista:** Cobra Sword (220: ataque 52, sword +3, 2 slots), Fabulous Legs (225: sword +2, físico 4%), Gnome Shield (200: físico 6%, energia 8%, shielding +2); com Prismatic Armor, Zaoan Helmet, Draken Boots, Foxtail Amulet e Butterfly Ring.
- **Barato:** Shiny Blade, Prismatic Armor, Prismatic Shield, Zaoan Helmet, Zaoan Legs, Draken Boots.
- **Impacto:** Shiny Blade para Cobra Sword dá uns +7% de dano no level 250 (sword 98); Fabulous Legs somam uns 1,8% a mais.

Melhor XP segura: Hero Fortress (1,55M). Melhor lucro seguro: Stonerefiner (611k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (12%) | Leve (64%) | 1,55M | 820k | 252k | 568k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (8%) | Leve (44%) | 1,23M | 629k | 226k | 404k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (23%) | Leve (73%) | 1,08M | 475k | 189k | 286k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (5%) | Leve (11%) | 1,06M | 761k | 161k | 600k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (3%) | Leve (7%) | 687k | 210k | 169k | 40k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (21%) | Leve (64%) | 274k | 0 | 52k | -52k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -24k/h |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (69%) | Pesado demais (188%) | 1,53M | 1,16M | 438k | 721k | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (109%) | Pesado demais (260%) | 668k | 360k | 513k | -153k | 3,5 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -78k/h |

Sem números aqui: Burster Spectre.

## Levels 250–300

**Gear**

- **Realista:** Cobra Sword (220: ataque 52, sword +3, 2 slots), Fabulous Legs (225: sword +2, físico 4%), Gnome Shield (200: físico 6%, energia 8%, shielding +2); com Prismatic Armor, Zaoan Helmet, Draken Boots, Foxtail Amulet e Butterfly Ring.
- **Barato:** Shiny Blade, Prismatic Armor, Prismatic Shield, Zaoan Helmet, Zaoan Legs, Draken Boots.
- **Impacto:** Shiny Blade para Cobra Sword dá uns +7% de dano no level 250 (sword 98); Fabulous Legs somam uns 1,8% a mais.

Melhor XP segura: Hero Fortress (1,74M). Melhor lucro seguro: Iksupan (856k).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (10%) | Leve (63%) | 1,74M | 917k | 263k | 655k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (22%) | Leve (71%) | 1,46M | 1,14M | 282k | 856k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (6%) | Leve (43%) | 1,34M | 685k | 234k | 452k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (18%) | Leve (74%) | 1,25M | 549k | 199k | 350k | 4,2 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (80%) | Pesado demais (399%) | 2,76M | 1,71M | 821k | 887k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (78%) | Pesado demais (457%) | 2,55M | 1,26M | 907k | 355k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Difícil (45%) | Pesado demais (180%) | 2,31M | 963k | 443k | 520k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | Pesado demais (419%) | 2,10M | 1,28M | 871k | 409k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 500k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (79%) | Pesado demais (290%) | 1,78M | 885k | 646k | 239k | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (55%) | Pesado demais (190%) | 1,76M | 1,33M | 463k | 872k | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (55%) | Pesado demais (223%) | 1,27M | 760k | 565k | 195k | 3,1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Difícil (44%) | Pesado demais (180%) | 1,24M | 804k | 470k | 334k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (48%) | Pesado (129%) | 1,17M | 746k | 283k | 463k | 1,7 | Fury 100% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (70%) | Pesado demais (341%) | 41k | 20k | 793k | -773k | 2,9 | Gazer Spectre 35%, Ripper Spectre 29%, Arachnophobica 22%; recebe 36% do dano físico: uma arma elemental ajuda; mais lucro com puxadas de até 2: -538k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (144%) | Pesado demais (733%) | 2,79M | 1,11M | 1,42M | -308k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -221k/h |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Mortal (85%) | Pesado demais (375%) | 1,66M | 561k | 805k | -244k | 3,0 | Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: -60k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Mortal (85%) | Pesado demais (385%) | 1,27M | 611k | 840k | -229k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: -45k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Mortal (96%) | Pesado demais (378%) | 1,15M | 514k | 801k | -286k | 3,1 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -118k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (144%) | Pesado demais (548%) | 974k | 493k | 1,10M | -608k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -248k/h |

## Levels 300–350

**Gear**

- **Realista (testado):** Falcon Longsword (300: duas mãos, ataque 56, sword +4, terra 10%, 2 slots), Lion Plate (270: sword +3, físico 6%, 2 slots), Cobra Hood (270: sword +1, físico 5%, 2 slots), Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring.
- **Barato / mais seguro:** Cobra Sword com escudo. O escudo dobra a redução de dano do Combat Mastery com pouca vida e mantém Shield Bash e Shield Slam; a espada de duas mãos dobra o bônus de dano (uns +7% num kill em vez de +3,6%).
- **Impacto:** Cobra Sword para Falcon Longsword dá uns +7% de dano no level 350 (sword 101), antes do dobro do Combat Mastery. Lion Plate e Cobra Hood somam sword +4 (uns +2,8%) e 11% de proteção física.

Melhor XP segura: Asura Mirror (2,88M). Melhor lucro seguro: Iksupan (1,07M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | Pesado demais (188%) | 2,88M | 1,20M | 483k | 719k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (8%) | Leve (66%) | 2,19M | 1,16M | 293k | 863k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (18%) | Leve (73%) | 1,76M | 1,37M | 304k | 1,07M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (5%) | Leve (44%) | 1,63M | 836k | 261k | 575k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (36%) | Pesado demais (187%) | 1,58M | 1,03M | 513k | 512k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (15%) | Leve (73%) | 1,46M | 645k | 211k | 434k | 4,3 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (40%) | Pesado (134%) | 1,44M | 922k | 302k | 620k | 1,7 | Fury 100% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (66%) | Pesado demais (407%) | 3,34M | 2,07M | 883k | 1,18M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (64%) | Pesado demais (481%) | 3,22M | 1,60M | 1,01M | 588k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (62%) | Pesado demais (438%) | 2,64M | 1,61M | 964k | 645k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 735k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (66%) | Pesado demais (302%) | 2,24M | 1,11M | 709k | 401k | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Difícil (46%) | Pesado demais (192%) | 2,13M | 1,62M | 491k | 1,13M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (70%) | Pesado demais (394%) | 2,10M | 709k | 894k | -185k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: -20k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (71%) | Pesado demais (402%) | 1,61M | 771k | 928k | -157k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: 2k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (45%) | Pesado demais (232%) | 1,60M | 957k | 620k | 336k | 3,1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (79%) | Pesado demais (397%) | 1,45M | 651k | 891k | -240k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -87k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (58%) | Pesado demais (234%) | 51k | 25k | 442k | -417k | 2,7 | Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 35% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -150k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (119%) | Pesado demais (767%) | 3,48M | 1,39M | 1,58M | -192k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -140k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (120%) | Pesado demais (572%) | 1,22M | 619k | 1,22M | -603k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -236k/h |

## Levels 350–400

**Gear**

- **Realista (testado):** Falcon Longsword (300: duas mãos, ataque 56, sword +4, terra 10%, 2 slots), Lion Plate (270: sword +3, físico 6%, 2 slots), Cobra Hood (270: sword +1, físico 5%, 2 slots), Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring.
- **Barato / mais seguro:** Cobra Sword com escudo. O escudo dobra a redução de dano do Combat Mastery com pouca vida e mantém Shield Bash e Shield Slam; a espada de duas mãos dobra o bônus de dano (uns +7% num kill em vez de +3,6%).
- **Impacto:** Cobra Sword para Falcon Longsword dá uns +7% de dano no level 350 (sword 101), antes do dobro do Combat Mastery. Lion Plate e Cobra Hood somam sword +4 (uns +2,8%) e 11% de proteção física.

Melhor XP segura: Asura Mirror (3,01M). Melhor lucro seguro: Were Lions (1,23M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (32%) | Pesado demais (172%) | 3,01M | 1,25M | 465k | 787k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (7%) | Leve (60%) | 2,26M | 1,19M | 282k | 911k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Lions](https://tibiamaps.io/map#33128,32251,11:2) | 150 | Seguro (39%) | Pesado demais (179%) | 2,25M | 1,71M | 476k | 1,23M | 3,9 | Werelion 44%, Werelioness 42%, White Lion 14% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (15%) | Leve (66%) | 1,88M | 1,47M | 298k | 1,17M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (39%) | Pesado demais (218%) | 1,72M | 1,03M | 616k | 414k | 3,1 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (31%) | Pesado demais (174%) | 1,69M | 1,10M | 503k | 598k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (4%) | Leve (38%) | 1,59M | 814k | 250k | 564k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (34%) | Pesado (129%) | 1,57M | 1,00M | 305k | 698k | 1,7 | Fury 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (13%) | Leve (68%) | 1,55M | 682k | 209k | 473k | 4,3 | Glooth Blob 28%, Rot Elemental 14%, Blood Beast 13% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | Pesado demais (397%) | 3,68M | 2,28M | 900k | 1,38M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (55%) | Pesado demais (447%) | 3,41M | 1,69M | 991k | 695k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (53%) | Pesado demais (410%) | 2,82M | 1,71M | 954k | 760k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 843k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (56%) | Pesado demais (280%) | 2,36M | 1,17M | 692k | 477k | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Difícil (60%) | Pesado demais (365%) | 2,22M | 749k | 876k | -127k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 10k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (60%) | Pesado demais (375%) | 1,72M | 824k | 914k | -90k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: 37k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (68%) | Pesado demais (370%) | 1,54M | 690k | 879k | -189k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -59k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (49%) | Pesado demais (258%) | 107k | 54k | 600k | -547k | 2,7 | Gazer Spectre 42%, Ripper Spectre 27%, Arachnophobica 20%; recebe 35% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -185k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (102%) | Pesado demais (715%) | 3,71M | 1,48M | 1,56M | -81k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -60k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Mortal (102%) | Pesado demais (538%) | 1,31M | 662k | 1,22M | -555k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -209k/h |

## Levels 400–450

**Gear**

- **Realista (o knight 500+ do modelo):** Falcon Plate (300: físico 12%, shielding +4), Falcon Greaves (300: sword +3, físico 7%, gelo 7%), Cobra Hood, Depth Calcei (150: físico 5%), Foxtail Amulet, Falcon Shield (300: físico 6%, fogo 10%), e uma espada elemental pro monstro da hunt: Gnome Sword (energia), Summerblade (fogo), Winterblade (gelo), Lion Longsword (terra). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; Falcon Greaves primeiro (sword +3 e 7% de físico num slot só).
- **Impacto:** os números de box a partir do 500 contam com esse set; só Falcon Plate, Greaves e Shield já tiram uns 25% do dano físico.

Melhor XP segura: Asura Mirror (3,20M). Melhor lucro seguro: Were Lions (1,31M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (28%) | Pesado demais (165%) | 3,20M | 1,33M | 458k | 874k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (49%) | Pesado demais (367%) | 3,78M | 2,34M | 868k | 1,47M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (48%) | Pesado demais (422%) | 3,60M | 1,78M | 982k | 799k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (75%) | Pesado demais (468%) | 3,39M | 2,01M | 1,15M | 861k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (46%) | Pesado demais (383%) | 2,94M | 1,79M | 937k | 852k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 933k/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (50%) | Pesado demais (340%) | 2,73M | 1,37M | 837k | 534k | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (59%) | Pesado demais (326%) | 2,50M | 1,19M | 833k | 360k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (49%) | Pesado demais (263%) | 2,47M | 1,23M | 680k | 545k | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (46%) | Pesado demais (347%) | 2,23M | 1,35M | 823k | 527k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (69%) | Pesado demais (427%) | 2,05M | 1,14M | 1,02M | 120k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (70%) | Pesado demais (371%) | 1,73M | 1,06M | 877k | 186k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (71%) | Pesado demais (327%) | 1,63M | 1,11M | 852k | 261k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (76%) | Pesado demais (579%) | 1,62M | 924k | 1,37M | -446k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -178k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (51%) | Pesado demais (208%) | 1,54M | 928k | 521k | 407k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (73%) | Pesado demais (288%) | 1,38M | 833k | 683k | 150k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Mortal (86%) | Pesado demais (460%) | 2,15M | 1,24M | 1,07M | 172k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Mortal (83%) | Pesado demais (519%) | 1,74M | 1,14M | 1,22M | -82k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 51k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

**Gear**

- **Realista (o knight 500+ do modelo):** Falcon Plate (300: físico 12%, shielding +4), Falcon Greaves (300: sword +3, físico 7%, gelo 7%), Cobra Hood, Depth Calcei (150: físico 5%), Foxtail Amulet, Falcon Shield (300: físico 6%, fogo 10%), e uma espada elemental pro monstro da hunt: Gnome Sword (energia), Summerblade (fogo), Winterblade (gelo), Lion Longsword (terra). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; Falcon Greaves primeiro (sword +3 e 7% de físico num slot só).
- **Impacto:** os números de box a partir do 500 contam com esse set; só Falcon Plate, Greaves e Shield já tiram uns 25% do dano físico.

Melhor XP segura: Asura Mirror (3,31M). Melhor lucro seguro: Were Lions (1,42M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (24%) | Pesado demais (154%) | 3,31M | 1,38M | 440k | 940k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (40%) | Pesado demais (326%) | 2,32M | 1,40M | 810k | 595k | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (79%) | Pesado demais (629%) | 4,01M | 1,60M | 1,53M | 75k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (44%) | Pesado demais (341%) | 3,88M | 2,40M | 842k | 1,56M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (42%) | Pesado demais (395%) | 3,73M | 1,84M | 960k | 885k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (67%) | Pesado demais (440%) | 3,53M | 2,09M | 1,14M | 957k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (41%) | Pesado demais (361%) | 3,06M | 1,86M | 922k | 942k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,01M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Difícil (44%) | Pesado demais (318%) | 2,83M | 1,42M | 819k | 601k | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (52%) | Pesado demais (307%) | 2,61M | 1,24M | 822k | 422k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (76%) | Pesado demais (434%) | 2,25M | 1,30M | 1,06M | 237k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (61%) | Pesado demais (403%) | 2,14M | 1,19M | 1,01M | 179k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (74%) | Pesado demais (491%) | 1,82M | 1,19M | 1,21M | -22k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 81k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (62%) | Pesado demais (349%) | 1,80M | 1,11M | 862k | 247k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (68%) | Pesado demais (548%) | 1,71M | 976k | 1,36M | -389k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -147k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (63%) | Pesado demais (306%) | 1,70M | 1,16M | 837k | 320k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Difícil (46%) | Pesado demais (196%) | 1,61M | 970k | 512k | 458k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (65%) | Pesado demais (272%) | 1,45M | 874k | 676k | 198k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

**Gear**

- **Realista (o knight 500+ do modelo):** Falcon Plate (300: físico 12%, shielding +4), Falcon Greaves (300: sword +3, físico 7%, gelo 7%), Cobra Hood, Depth Calcei (150: físico 5%), Foxtail Amulet, Falcon Shield (300: físico 6%, fogo 10%), e uma espada elemental pro monstro da hunt: Gnome Sword (energia), Summerblade (fogo), Winterblade (gelo), Lion Longsword (terra). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; Falcon Greaves primeiro (sword +3 e 7% de físico num slot só).
- **Impacto:** os números de box a partir do 500 contam com esse set; só Falcon Plate, Greaves e Shield já tiram uns 25% do dano físico.

Melhor XP segura: Winter Court (4,51M). Melhor lucro seguro: Were Hyenas (2,02M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (33%) | Pesado demais (305%) | 4,51M | 2,23M | 826k | 1,41M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (38%) | Pesado demais (276%) | 4,44M | 2,75M | 727k | 2,02M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (19%) | Pesado (118%) | 3,84M | 1,60M | 357k | 1,24M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (32%) | Pesado demais (272%) | 3,55M | 2,16M | 775k | 1,38M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (35%) | Pesado demais (244%) | 3,41M | 1,71M | 704k | 1,00M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (32%) | Pesado demais (251%) | 2,73M | 1,65M | 697k | 953k | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (35%) | Pesado (148%) | 1,92M | 1,16M | 437k | 722k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (64%) | Pesado demais (497%) | 4,69M | 1,87M | 1,34M | 533k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (57%) | Pesado demais (357%) | 4,11M | 2,44M | 1,02M | 1,42M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Difícil (41%) | Pesado demais (233%) | 3,05M | 1,46M | 701k | 754k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (60%) | Pesado demais (335%) | 2,69M | 1,55M | 922k | 626k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (49%) | Pesado demais (315%) | 2,51M | 1,40M | 889k | 509k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (50%) | Pesado demais (275%) | 2,21M | 1,36M | 762k | 596k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (59%) | Pesado demais (384%) | 2,15M | 1,41M | 1,07M | 340k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (50%) | Pesado demais (406%) | 2,11M | 1,21M | 1,15M | 55k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 106k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (49%) | Pesado demais (233%) | 2,10M | 1,43M | 718k | 713k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (53%) | Pesado demais (220%) | 1,76M | 1,06M | 611k | 452k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

**Gear**

- **Realista (o knight 500+ do modelo):** Falcon Plate (300: físico 12%, shielding +4), Falcon Greaves (300: sword +3, físico 7%, gelo 7%), Cobra Hood, Depth Calcei (150: físico 5%), Foxtail Amulet, Falcon Shield (300: físico 6%, fogo 10%), e uma espada elemental pro monstro da hunt: Gnome Sword (energia), Summerblade (fogo), Winterblade (gelo), Lion Longsword (terra). Gemas guardian na Wheel (resistências).
- **Barato:** Falcon Longsword, Lion Plate, Cobra Hood, Fabulous Legs, Draken Boots, Foxtail Amulet, Butterfly Ring; Falcon Greaves primeiro (sword +3 e 7% de físico num slot só).
- **Impacto:** os números de box a partir do 500 contam com esse set; só Falcon Plate, Greaves e Shield já tiram uns 25% do dano físico.

Melhor XP segura: Winter Court (4,63M). Melhor lucro seguro: Were Hyenas (2,11M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (30%) | Pesado demais (288%) | 4,63M | 2,29M | 809k | 1,48M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (34%) | Pesado demais (261%) | 4,55M | 2,81M | 704k | 2,11M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (17%) | Pesado (114%) | 4,03M | 1,68M | 346k | 1,33M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | Pesado demais (259%) | 3,67M | 2,23M | 763k | 1,47M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (31%) | Pesado demais (233%) | 3,52M | 1,77M | 692k | 1,07M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | Pesado demais (223%) | 3,16M | 1,51M | 692k | 813k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (29%) | Pesado demais (237%) | 2,79M | 1,69M | 683k | 1,01M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (32%) | Pesado (141%) | 1,98M | 1,20M | 428k | 770k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (58%) | Pesado demais (483%) | 4,94M | 1,97M | 1,36M | 617k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (51%) | Pesado demais (340%) | 4,25M | 2,52M | 1,01M | 1,51M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (55%) | Pesado demais (318%) | 2,77M | 1,60M | 911k | 685k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Difícil (44%) | Pesado demais (299%) | 2,57M | 1,43M | 873k | 561k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (45%) | Pesado demais (260%) | 2,26M | 1,39M | 745k | 647k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (53%) | Pesado demais (364%) | 2,20M | 1,44M | 1,05M | 393k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (46%) | Pesado demais (386%) | 2,18M | 1,25M | 1,14M | 110k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 140k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (45%) | Pesado demais (222%) | 2,16M | 1,48M | 707k | 769k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (48%) | Pesado demais (209%) | 1,82M | 1,09M | 600k | 494k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), com tiers da Forge (cada tier soma onslaught, ruse ou momentum). Existem peças melhores, mas o modelo para no set Falcon.

Melhor XP segura: Winter Court (4,77M). Melhor lucro seguro: Were Hyenas (2,23M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (27%) | Pesado demais (275%) | 4,77M | 2,36M | 793k | 1,57M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (31%) | Pesado demais (252%) | 4,72M | 2,92M | 688k | 2,23M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (16%) | Pesado (105%) | 4,03M | 1,68M | 324k | 1,35M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (26%) | Pesado demais (249%) | 3,82M | 2,32M | 756k | 1,57M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (29%) | Pesado demais (221%) | 3,61M | 1,81M | 678k | 1,13M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (34%) | Pesado demais (212%) | 3,24M | 1,55M | 680k | 866k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (27%) | Pesado demais (227%) | 2,89M | 1,75M | 675k | 1,07M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | Pesado demais (286%) | 2,65M | 1,48M | 865k | 616k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (29%) | Pesado (134%) | 2,04M | 1,23M | 417k | 812k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (53%) | Pesado demais (455%) | 5,01M | 2,00M | 1,32M | 675k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (47%) | Pesado demais (323%) | 4,36M | 2,59M | 993k | 1,59M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (50%) | Pesado demais (304%) | 2,86M | 1,64M | 900k | 744k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (41%) | Pesado demais (249%) | 2,35M | 1,44M | 738k | 704k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (49%) | Pesado demais (348%) | 2,27M | 1,49M | 1,04M | 448k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (42%) | Pesado demais (368%) | 2,25M | 1,29M | 1,12M | 163k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Difícil (41%) | Pesado demais (211%) | 2,23M | 1,52M | 695k | 824k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Difícil (44%) | Pesado demais (200%) | 1,88M | 1,13M | 592k | 538k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), com tiers da Forge (cada tier soma onslaught, ruse ou momentum). Existem peças melhores, mas o modelo para no set Falcon.

Melhor XP segura: Winter Court (4,93M). Melhor lucro seguro: Were Hyenas (2,36M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (25%) | Pesado demais (263%) | 4,93M | 2,44M | 780k | 1,66M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (29%) | Pesado demais (243%) | 4,90M | 3,03M | 670k | 2,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (14%) | Pesado (100%) | 4,15M | 1,73M | 309k | 1,42M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (24%) | Pesado demais (233%) | 3,85M | 2,35M | 729k | 1,62M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (26%) | Pesado demais (212%) | 3,73M | 1,87M | 665k | 1,21M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (31%) | Pesado demais (203%) | 3,34M | 1,59M | 670k | 924k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (24%) | Pesado demais (218%) | 3,00M | 1,82M | 667k | 1,15M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (37%) | Pesado demais (273%) | 2,73M | 1,52M | 852k | 672k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (38%) | Pesado demais (236%) | 2,40M | 1,47M | 720k | 755k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (38%) | Pesado demais (352%) | 2,34M | 1,34M | 1,12M | 220k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | Pesado demais (202%) | 2,31M | 1,57M | 685k | 888k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (27%) | Pesado (128%) | 2,10M | 1,27M | 409k | 862k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | Pesado demais (191%) | 1,94M | 1,17M | 582k | 584k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (49%) | Pesado demais (431%) | 5,11M | 2,04M | 1,30M | 742k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (43%) | Pesado demais (309%) | 4,50M | 2,67M | 979k | 1,69M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (46%) | Pesado demais (290%) | 2,94M | 1,69M | 889k | 806k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (45%) | Pesado demais (330%) | 2,32M | 1,52M | 1,02M | 501k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), com tiers da Forge (cada tier soma onslaught, ruse ou momentum). Existem peças melhores, mas o modelo para no set Falcon.

Melhor XP segura: Were Hyenas (5,10M). Melhor lucro seguro: Were Hyenas (2,50M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (27%) | Pesado demais (235%) | 5,10M | 3,16M | 653k | 2,50M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | Pesado demais (247%) | 4,97M | 2,46M | 752k | 1,71M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | Pesado demais (294%) | 4,60M | 2,73M | 962k | 1,77M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (13%) | Pesado (95%) | 4,21M | 1,75M | 306k | 1,45M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (22%) | Pesado demais (227%) | 4,03M | 2,45M | 725k | 1,72M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (24%) | Pesado demais (201%) | 3,81M | 1,91M | 650k | 1,26M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (29%) | Pesado demais (194%) | 3,44M | 1,64M | 658k | 980k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (23%) | Pesado demais (207%) | 3,05M | 1,85M | 649k | 1,20M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (34%) | Pesado demais (262%) | 2,81M | 1,57M | 842k | 728k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (35%) | Pesado demais (229%) | 2,50M | 1,54M | 717k | 819k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (36%) | Pesado demais (337%) | 2,41M | 1,38M | 1,10M | 273k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (35%) | Pesado demais (192%) | 2,35M | 1,60M | 669k | 936k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (25%) | Pesado (123%) | 2,17M | 1,31M | 400k | 908k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | Pesado demais (184%) | 2,00M | 1,20M | 573k | 630k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | Pesado demais (415%) | 5,28M | 2,11M | 1,29M | 817k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Difícil (43%) | Pesado demais (279%) | 3,04M | 1,75M | 882k | 869k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Difícil (41%) | Pesado demais (319%) | 2,41M | 1,58M | 1,02M | 561k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt (Gnome Sword, Summerblade, Winterblade, Lion Longsword), com tiers da Forge (cada tier soma onslaught, ruse ou momentum). Existem peças melhores, mas o modelo para no set Falcon.

Melhor XP segura: Were Hyenas (5,21M). Melhor lucro seguro: Were Hyenas (2,60M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (25%) | Pesado demais (225%) | 5,21M | 3,23M | 627k | 2,60M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (22%) | Pesado demais (240%) | 5,18M | 2,56M | 744k | 1,82M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (37%) | Pesado demais (285%) | 4,77M | 2,83M | 955k | 1,87M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (12%) | Pesado (92%) | 4,38M | 1,83M | 302k | 1,52M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (21%) | Pesado demais (217%) | 4,14M | 2,52M | 710k | 1,81M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (23%) | Pesado demais (193%) | 3,92M | 1,97M | 636k | 1,33M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (27%) | Pesado demais (187%) | 3,54M | 1,69M | 647k | 1,04M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (21%) | Pesado demais (200%) | 3,17M | 1,92M | 643k | 1,27M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | Pesado demais (268%) | 3,14M | 1,81M | 874k | 934k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (32%) | Pesado demais (251%) | 2,89M | 1,61M | 829k | 781k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (33%) | Pesado demais (217%) | 2,54M | 1,56M | 698k | 866k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (33%) | Pesado demais (323%) | 2,49M | 1,42M | 1,09M | 330k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (39%) | Pesado demais (304%) | 2,46M | 1,61M | 998k | 613k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (32%) | Pesado demais (186%) | 2,45M | 1,67M | 662k | 1,01M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (23%) | Pesado (117%) | 2,22M | 1,34M | 389k | 951k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (35%) | Pesado demais (176%) | 2,05M | 1,24M | 562k | 676k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (42%) | Pesado demais (399%) | 5,44M | 2,17M | 1,28M | 889k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Nagas (5,59M). Melhor lucro seguro: Were Hyenas (2,66M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (40%) | Pesado demais (384%) | 5,59M | 2,23M | 1,27M | 965k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (20%) | Pesado demais (230%) | 5,33M | 2,64M | 728k | 1,91M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (23%) | Pesado demais (212%) | 5,26M | 3,25M | 596k | 2,66M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | Pesado demais (272%) | 4,88M | 2,89M | 936k | 1,96M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (12%) | Pesado (90%) | 4,57M | 1,91M | 302k | 1,60M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (68%) | Pesado demais (694%) | 4,73M | 2,89M | 2,24M | 654k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (61%) | Pesado demais (785%) | 3,96M | 2,31M | 2,52M | -213k | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 3k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Mortal (83%) | Pesado demais (812%) | 3,94M | 2,50M | 2,64M | -141k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -6k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (136%) | Pesado demais (1215%) | 3,52M | 1,88M | 3,92M | -2,05M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -758k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (110%) | Pesado demais (861%) | 3,47M | 2,35M | 2,75M | -400k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -105k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (125%) | Pesado demais (1060%) | 3,15M | 2,51M | 3,42M | -916k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -373k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (101%) | Pesado demais (870%) | 3,13M | 1,59M | 2,81M | -1,22M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -343k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (115%) | Pesado demais (954%) | 3,10M | 1,95M | 3,06M | -1,11M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -399k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Mortal (81%) | Pesado demais (505%) | 2,76M | 446k | 1,68M | -1,23M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -446k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (111%) | Pesado demais (1038%) | 2,21M | 1,22M | 3,38M | -2,17M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -784k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Nagas (5,71M). Melhor lucro seguro: Were Hyenas (2,70M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (37%) | Pesado demais (368%) | 5,71M | 2,28M | 1,25M | 1,03M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (19%) | Pesado demais (220%) | 5,43M | 2,69M | 709k | 1,98M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (22%) | Pesado demais (200%) | 5,27M | 3,26M | 564k | 2,70M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (33%) | Pesado demais (261%) | 4,98M | 2,96M | 920k | 2,04M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (11%) | Pesado (87%) | 4,73M | 1,97M | 299k | 1,67M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (64%) | Pesado demais (666%) | 4,83M | 2,96M | 2,22M | 734k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (58%) | Pesado demais (752%) | 4,04M | 2,35M | 2,50M | -144k | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 40k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (78%) | Pesado demais (778%) | 4,02M | 2,55M | 2,62M | -69k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 38k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (76%) | Pesado demais (488%) | 2,83M | 457k | 1,67M | -1,21M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -437k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (128%) | Pesado demais (1172%) | 3,62M | 1,93M | 3,92M | -1,99M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -726k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (104%) | Pesado demais (829%) | 3,56M | 2,41M | 2,74M | -329k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -62k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (118%) | Pesado demais (1024%) | 3,24M | 2,58M | 3,42M | -843k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -330k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (95%) | Pesado demais (839%) | 3,22M | 1,63M | 2,81M | -1,17M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -314k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (108%) | Pesado demais (914%) | 3,17M | 2,00M | 3,04M | -1,04M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -367k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (104%) | Pesado demais (999%) | 2,26M | 1,25M | 3,37M | -2,12M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -756k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Nagas (5,96M). Melhor lucro seguro: Were Hyenas (2,66M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (35%) | Pesado demais (356%) | 5,96M | 2,38M | 1,24M | 1,14M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (18%) | Pesado demais (219%) | 5,75M | 2,85M | 725k | 2,12M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (20%) | Pesado demais (184%) | 5,17M | 3,20M | 539k | 2,66M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (31%) | Pesado demais (251%) | 5,16M | 3,06M | 911k | 2,15M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (10%) | Pesado (80%) | 4,64M | 1,93M | 283k | 1,65M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (60%) | Pesado demais (636%) | 4,96M | 3,03M | 2,19M | 838k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (54%) | Pesado demais (731%) | 4,19M | 2,45M | 2,51M | -63k | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 82k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (73%) | Pesado demais (748%) | 4,15M | 2,64M | 2,60M | 35k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 96k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (72%) | Pesado demais (468%) | 2,92M | 470k | 1,65M | -1,18M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -419k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (121%) | Pesado demais (1124%) | 3,70M | 1,97M | 3,89M | -1,92M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -689k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (98%) | Pesado demais (798%) | 3,67M | 2,48M | 2,72M | -239k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -11k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (111%) | Pesado demais (982%) | 3,34M | 2,65M | 3,39M | -735k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -273k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (90%) | Pesado demais (805%) | 3,29M | 1,67M | 2,78M | -1,11M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -286k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (102%) | Pesado demais (888%) | 3,28M | 2,07M | 3,05M | -981k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -335k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (98%) | Pesado demais (965%) | 2,33M | 1,28M | 3,37M | -2,08M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -737k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Nagas (6,14M). Melhor lucro seguro: Were Hyenas (2,77M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (33%) | Pesado demais (345%) | 6,14M | 2,45M | 1,23M | 1,22M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (17%) | Pesado demais (211%) | 5,89M | 2,92M | 709k | 2,21M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (19%) | Pesado demais (178%) | 5,32M | 3,29M | 520k | 2,77M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (29%) | Pesado demais (241%) | 5,26M | 3,12M | 893k | 2,23M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (10%) | Pesado (76%) | 4,69M | 1,95M | 279k | 1,67M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (57%) | Pesado demais (617%) | 5,11M | 3,12M | 2,19M | 933k | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (51%) | Pesado demais (705%) | 4,31M | 2,51M | 2,50M | 13k | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 122k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (70%) | Pesado demais (720%) | 4,25M | 2,70M | 2,58M | 114k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 4: 157k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (68%) | Pesado demais (453%) | 2,99M | 483k | 1,65M | -1,16M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -403k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (114%) | Pesado demais (1091%) | 3,83M | 2,04M | 3,90M | -1,86M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -659k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (93%) | Pesado demais (771%) | 3,78M | 2,55M | 2,71M | -160k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 35k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (105%) | Pesado demais (947%) | 3,42M | 2,72M | 3,37M | -651k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -226k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (85%) | Pesado demais (777%) | 3,39M | 1,72M | 2,77M | -1,05M | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -257k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (97%) | Pesado demais (854%) | 3,36M | 2,12M | 3,02M | -908k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -299k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (93%) | Pesado demais (931%) | 2,39M | 1,32M | 3,35M | -2,03M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -707k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

**Gear:** Falcon Plate, Falcon Greaves, Cobra Hood, Depth Calcei, Foxtail Amulet, Falcon Shield e uma espada elemental certa pra hunt, com tiers da Forge (cada tier soma onslaught, ruse ou momentum). **Rotação, imbuements:** igual ao 600–800.

Melhor XP segura: Nagas (6,19M). Melhor lucro seguro: Were Hyenas (2,83M).

| Instância | A partir do level | Perigo | Contínuo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (31%) | Pesado demais (327%) | 6,19M | 2,47M | 1,20M | 1,27M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (16%) | Pesado demais (201%) | 5,98M | 2,96M | 687k | 2,28M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (28%) | Pesado demais (235%) | 5,47M | 3,24M | 890k | 2,35M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (18%) | Pesado demais (169%) | 5,36M | 3,32M | 490k | 2,83M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (9%) | Leve (71%) | 4,69M | 1,95M | 276k | 1,68M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (54%) | Pesado demais (596%) | 5,25M | 3,21M | 2,18M | 1,03M | 6,8 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (49%) | Pesado demais (683%) | 4,43M | 2,58M | 2,49M | 92k | 6,1 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 164k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (66%) | Pesado demais (696%) | 4,36M | 2,77M | 2,57M | 195k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 4: 231k/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Difícil (65%) | Pesado demais (437%) | 3,06M | 494k | 1,63M | -1,14M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -386k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (109%) | Pesado demais (1049%) | 3,91M | 2,09M | 3,87M | -1,78M | 3,9 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -623k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (88%) | Pesado demais (744%) | 3,88M | 2,62M | 2,70M | -80k | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 83k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (100%) | Pesado demais (921%) | 3,54M | 2,81M | 3,38M | -569k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -181k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Mortal (81%) | Pesado demais (752%) | 3,48M | 1,77M | 2,76M | -996k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -229k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Mortal (92%) | Pesado demais (827%) | 3,46M | 2,18M | 3,02M | -838k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -263k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Mortal (88%) | Pesado demais (901%) | 2,46M | 1,36M | 3,34M | -1,99M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -679k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Instâncias sem números
- **Gazer Spectre** (a partir do level 50): sem números abaixo do level 250: antes disso o knight típico não consegue matar os monstros: eles recebem 15% do dano físico.
- **Burster Spectre** (a partir do level 150): sem números abaixo do level 500, quando o knight típico ganha uma espada elemental: antes disso o knight típico não consegue matar os monstros: eles recebem 0% do dano físico.
- **Pumin Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Undead Seal** (a partir do level 400): não há spawns dela nos dados do mapa do Canary.
- **Crypt PT** (a partir do level 800): hunt de time; os monstros são mais novos que os dados do Canary que o modelo usa.
- **Crypt Solo** (a partir do level 800): os monstros são mais novos que os dados do Canary que o modelo usa.

## Fontes
- O menu de instâncias do King Aslan (dezembro de 2026): as instâncias e os levels mínimos sugeridos.
- TibiaWiki: experiência e estatísticas de loot dos monstros, preços de NPC, magias (valores de junho de 2026).
- Canary (servidor open-source): spawns, ataques e resistências dos monstros.
- tibiamaps.io para os links.
