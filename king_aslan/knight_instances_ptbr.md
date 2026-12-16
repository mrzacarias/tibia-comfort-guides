# Hunts instanciadas do King Aslan: knight (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um knight solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos de knight](../README.md), calibrado com uma hunt testada (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o knight típico aguenta com segurança: 50: 434k (Stonerefiner); 100: 1,08M (Hero Fortress); 150: 1,40M (Hero Fortress); 200: 1,55M (Hero Fortress); 250: 1,95M (Asura Mirror); 300: 2,69M (Asura Mirror); 400: 3,20M (Asura Mirror); 500: 4,51M (Winter Court); 600: 4,77M (Winter Court); 800: 5,59M (Nagas); 1000: 6,19M (Nagas).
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

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é o knight típico dos guias públicos: o equipamento e a curva de skill deles abaixo do level 500, e a partir do 500 um knight 500+ comprado, com espada elemental escolhida para os monstros. Kit: sem imbuements nos números (como nas hunts testadas). Um set barato de imbuements que vale pôr: Basic Vampirism (5% de life leech) e Basic Void (3% de mana leech) na arma, Basic Void no capacete; baixa os supplies, não a XP. Roda do Destino: augment do Groundshaker (cooldown do `exori mas` de 8 para 6 segundos) a partir do 100, Combat Mastery a partir do 300.
- **Puxadas:** cada instância é testada com puxadas de 1 (o grupo de cada spawn) até 8 monstros pela rota dos spawns, com o respawn nos tempos de spawn do próprio Canary (o King Aslan roda em Canary; ainda não medido). A tabela mostra a puxada com mais XP que continua segura; quando nenhuma é segura, as mais seguras (até 10 pontos acima do menor perigo). **Box** é a média de monstros por puxada que você realmente consegue.
- **Perigo** é o quanto a sua vida cai na pior rodada que aparece mais ou menos uma vez em 1.000 rodadas (uns 30 minutos de luta) na puxada do percentil 90: cada golpe sorteado do jeito que o servidor sorteia (a maioria cai no meio da faixa; o golpe máximo de um monstro é raro), os golpes da rodada espalhados pelos 2 segundos dela e a sua cura regular mais forte (`exura ico`) uma vez por segundo; as potions não entram, então são margem extra. Onde um terço ou mais dos monstros te paralisam (asuras, furies e outros), o Perigo usa a pior puxada, mais um monstro chegando e nenhuma cura no meio: paralisado, você não consegue recuar nem sair dos beams. É uma parte da sua vida. **Seguro** é até 40%, **Difícil** até 80%, **Mortal** acima disso.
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

Melhor XP segura: Stonerefiner (434k). Melhor lucro seguro: Stonerefiner (205k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (36%) | 434k | 312k | 107k | 205k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | 319k | 97k | 114k | -16k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (27%) | 215k | 0 | 64k | -64k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (75%) | 471k | 241k | 171k | 70k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (68%) | 379k | 200k | 202k | -2k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (380%) | 637k | 394k | 572k | -178k | 4,3 | Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -154k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Hero Fortress (1,08M). Melhor lucro seguro: Stonerefiner (390k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (38%) | 1,08M | 571k | 260k | 311k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (19%) | 792k | 0 | 291k | -291k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -51k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (35%) | 790k | 405k | 247k | 158k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 744k | 535k | 158k | 377k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (9%) | 542k | 165k | 176k | -10k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (183%) | 1,40M | 864k | 663k | 201k | 4,3 | Werehyaena 72%, Werehyaena Shaman 28% |

Sem números aqui: Gazer Spectre.

## Levels 150–200

Melhor XP segura: Hero Fortress (1,40M). Melhor lucro seguro: Hero Fortress (474k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (23%) | 1,40M | 736k | 262k | 474k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (27%) | 1,03M | 526k | 228k | 297k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (28%) | 984k | 425k | 204k | 220k | 4,1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro com puxadas de até 2: 242k/h |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | 850k | 611k | 159k | 451k | 3,3 | Stonerefiner 100% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (5%) | 634k | 193k | 184k | 10k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 243k | 0 | 58k | -58k | 1,9 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -29k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 1,13M | 844k | 433k | 411k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (87%) | 513k | 277k | 483k | -207k | 2,9 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -113k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Hero Fortress (1,55M). Melhor lucro seguro: Stonerefiner (611k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (16%) | 1,55M | 820k | 252k | 568k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (20%) | 1,23M | 629k | 226k | 404k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (6%) | 1,06M | 761k | 161k | 600k | 3,3 | Stonerefiner 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (20%) | 1,06M | 456k | 191k | 265k | 4,1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro com puxadas de até 2: 290k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (3%) | 687k | 210k | 169k | 40k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (8%) | 274k | 0 | 52k | -52k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -24k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (44%) | 1,26M | 946k | 409k | 537k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (64%) | 599k | 323k | 473k | -150k | 2,9 | Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -78k/h |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Asura Mirror (1,95M). Melhor lucro seguro: Iksupan (856k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 1,95M | 812k | 394k | 418k | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | 1,74M | 917k | 263k | 655k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (16%) | 1,46M | 1,14M | 282k | 856k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (35%) | 1,45M | 1,09M | 429k | 658k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (16%) | 1,34M | 685k | 234k | 452k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (16%) | 1,21M | 523k | 201k | 322k | 4,1 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (38%) | 1,05M | 629k | 463k | 166k | 2,2 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (37%) | 761k | 257k | 316k | -60k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (37%) | 621k | 403k | 191k | 213k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (79%) | 2,76M | 1,71M | 821k | 887k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (58%) | 2,03M | 1,00M | 730k | 273k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | 2,01M | 1,22M | 769k | 454k | 4,0 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 500k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (47%) | 1,59M | 792k | 580k | 212k | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (51%) | 1,17M | 746k | 283k | 463k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (77%) | 1,06M | 473k | 733k | -259k | 2,6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -118k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (52%) | 1,03M | 494k | 676k | -182k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: -45k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (75%) | 903k | 457k | 1,01M | -554k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -248k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (54%) | 38k | 19k | 578k | -559k | 2,0 | Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; recebe 43% do dano físico: uma arma elemental ajuda; mais lucro com puxadas de até 2: -538k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (122%) | 2,79M | 1,11M | 1,42M | -308k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -221k/h |

## Levels 300–350

Melhor XP segura: Asura Mirror (2,69M). Melhor lucro seguro: Iksupan (1,07M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 2,69M | 1,12M | 463k | 658k | 3,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 2,19M | 1,16M | 293k | 863k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 1,99M | 989k | 633k | 357k | 2,9 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (13%) | 1,76M | 1,37M | 304k | 1,07M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (29%) | 1,76M | 1,32M | 456k | 861k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (14%) | 1,63M | 836k | 261k | 575k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (40%) | 1,58M | 1,03M | 513k | 512k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (14%) | 1,43M | 617k | 213k | 404k | 4,2 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (36%) | 1,40M | 841k | 550k | 291k | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (31%) | 960k | 323k | 344k | -20k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (36%) | 719k | 345k | 343k | 2k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (65%) | 3,34M | 2,07M | 883k | 1,18M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (67%) | 2,64M | 1,61M | 964k | 645k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 735k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (48%) | 2,54M | 1,26M | 806k | 454k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (43%) | 1,44M | 922k | 302k | 620k | 1,7 | Fury 100% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (64%) | 1,34M | 599k | 814k | -215k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -87k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (62%) | 1,14M | 574k | 1,12M | -547k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -236k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (53%) | 48k | 24k | 419k | -395k | 2,8 | Gazer Spectre 42%, Ripper Spectre 26%, Arachnophobica 20%; recebe 33% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -150k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (101%) | 3,48M | 1,39M | 1,58M | -192k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -140k/h |

## Levels 350–400

Melhor XP segura: Asura Mirror (2,93M). Melhor lucro seguro: Iksupan (1,17M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 2,93M | 1,22M | 457k | 764k | 4,1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 2,65M | 1,31M | 777k | 533k | 4,3 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (38%) | 2,36M | 1,17M | 692k | 477k | 3,5 | Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | 2,26M | 1,19M | 282k | 911k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (39%) | 2,02M | 1,51M | 476k | 1,03M | 3,5 | Werelion 51%, Werelioness 49% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (11%) | 1,88M | 1,47M | 298k | 1,17M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 1,70M | 572k | 666k | -93k | 2,0 | Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 10k/h |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (35%) | 1,69M | 1,10M | 503k | 598k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (12%) | 1,59M | 814k | 250k | 564k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (37%) | 1,57M | 1,00M | 305k | 698k | 1,7 | Fury 100% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (12%) | 1,51M | 653k | 212k | 441k | 4,2 | Glooth Blob 26%, Blood Beast 19%, Rot Elemental 13%; mais lucro com puxadas de até 2: 473k/h |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (30%) | 1,51M | 906k | 542k | 364k | 2,4 | Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (37%) | 1,38M | 663k | 729k | -66k | 2,0 | Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: 37k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Seguro (36%) | 45k | 23k | 209k | -185k | 2,0 | Gazer Spectre 47%, Ripper Spectre 26%, Arachnophobica 20%; recebe 36% do dano físico: uma arma elemental ajuda |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | 3,68M | 2,28M | 900k | 1,38M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (57%) | 2,82M | 1,71M | 954k | 760k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 843k/h |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (55%) | 1,42M | 635k | 801k | -166k | 2,6 | Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -59k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (53%) | 1,21M | 614k | 1,11M | -501k | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -209k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (86%) | 3,71M | 1,48M | 1,56M | -81k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -60k/h |

## Levels 400–450

Melhor XP segura: Asura Mirror (3,20M). Melhor lucro seguro: Iksupan (1,27M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 3,20M | 1,33M | 458k | 874k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 2,85M | 1,41M | 784k | 628k | 4,4 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 2,05M | 975k | 689k | 286k | 3,2 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (36%) | 2,01M | 1,01M | 615k | 395k | 3,5 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 1,57M | 1,07M | 813k | 258k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 1,55M | 863k | 755k | 108k | 2,2 | Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 1,54M | 928k | 521k | 407k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 1,01M | 584k | 418k | 166k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 833k | 502k | 354k | 148k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 678k | 444k | 392k | 51k | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (75%) | 3,93M | 1,57M | 1,57M | 2k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (49%) | 3,78M | 2,34M | 868k | 1,47M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (50%) | 2,94M | 1,79M | 937k | 852k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 933k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (54%) | 2,55M | 1,51M | 859k | 654k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (51%) | 1,82M | 1,10M | 680k | 419k | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (49%) | 1,64M | 1,01M | 840k | 170k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (65%) | 1,57M | 897k | 1,32M | -419k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -178k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Winter Court (3,73M). Melhor lucro seguro: Were Hyenas (1,33M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 3,73M | 1,84M | 960k | 885k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (40%) | 3,31M | 2,05M | 725k | 1,33M | 4,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (32%) | 3,31M | 1,38M | 440k | 940k | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 2,93M | 1,78M | 810k | 970k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,01M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 2,71M | 1,36M | 784k | 577k | 4,8 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 2,40M | 1,14M | 762k | 382k | 3,8 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 1,88M | 1,05M | 881k | 170k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 1,63M | 1,11M | 798k | 315k | 3,1 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 1,61M | 970k | 512k | 458k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 1,40M | 843k | 654k | 189k | 2,2 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (40%) | 1,32M | 862k | 846k | 16k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 81k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 1,10M | 676k | 496k | 180k | 2,1 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 1,06M | 612k | 410k | 202k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (67%) | 4,01M | 1,60M | 1,53M | 75k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (47%) | 2,65M | 1,57M | 844k | 730k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (45%) | 1,89M | 1,15M | 668k | 477k | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (57%) | 1,66M | 947k | 1,31M | -363k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -147k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (4,51M). Melhor lucro seguro: Were Hyenas (2,02M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | 4,51M | 2,23M | 826k | 1,41M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (36%) | 4,44M | 2,75M | 727k | 2,02M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (25%) | 3,84M | 1,60M | 357k | 1,24M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (35%) | 3,55M | 2,16M | 775k | 1,38M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (32%) | 3,41M | 1,71M | 704k | 1,00M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (39%) | 3,10M | 1,84M | 757k | 1,08M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (33%) | 3,05M | 1,46M | 701k | 754k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 2,56M | 1,47M | 881k | 594k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (33%) | 2,40M | 1,34M | 844k | 493k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 2,23M | 1,35M | 574k | 772k | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 2,21M | 1,36M | 762k | 596k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (31%) | 2,10M | 1,43M | 718k | 713k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 2,03M | 1,33M | 999k | 331k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (27%) | 1,92M | 1,16M | 437k | 722k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 1,76M | 1,06M | 611k | 452k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (37%) | 1,68M | 961k | 898k | 64k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (54%) | 4,69M | 1,87M | 1,34M | 533k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (4,63M). Melhor lucro seguro: Were Hyenas (2,11M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 4,63M | 2,29M | 809k | 1,48M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (33%) | 4,55M | 2,81M | 704k | 2,11M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (23%) | 4,03M | 1,68M | 346k | 1,33M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (31%) | 3,67M | 2,23M | 763k | 1,47M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (29%) | 3,52M | 1,77M | 692k | 1,07M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 3,19M | 1,89M | 744k | 1,15M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (30%) | 3,16M | 1,51M | 692k | 813k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 2,77M | 1,60M | 911k | 685k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 2,57M | 1,43M | 873k | 561k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (32%) | 2,29M | 1,38M | 562k | 822k | 3,4 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (36%) | 2,26M | 1,39M | 745k | 647k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (28%) | 2,16M | 1,48M | 707k | 769k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (38%) | 2,12M | 1,21M | 1,09M | 119k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 140k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 2,09M | 1,37M | 984k | 382k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (24%) | 1,98M | 1,20M | 428k | 770k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 1,82M | 1,09M | 600k | 494k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (49%) | 4,94M | 1,97M | 1,36M | 617k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (4,77M). Melhor lucro seguro: Were Hyenas (2,23M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (25%) | 4,77M | 2,36M | 793k | 1,57M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (30%) | 4,72M | 2,92M | 688k | 2,23M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (21%) | 4,03M | 1,68M | 324k | 1,35M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | 3,82M | 2,32M | 756k | 1,57M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (26%) | 3,61M | 1,81M | 678k | 1,13M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (32%) | 3,30M | 1,96M | 733k | 1,22M | 3,3 | True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (28%) | 3,24M | 1,55M | 680k | 866k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (38%) | 2,89M | 1,75M | 675k | 1,07M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 2,86M | 1,64M | 900k | 744k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (35%) | 2,65M | 1,48M | 865k | 616k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (33%) | 2,35M | 1,44M | 738k | 704k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 2,27M | 1,49M | 1,04M | 448k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (40%) | 2,25M | 1,29M | 1,12M | 163k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (26%) | 2,23M | 1,52M | 695k | 824k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (22%) | 2,04M | 1,23M | 417k | 812k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (31%) | 1,88M | 1,13M | 592k | 538k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | 5,01M | 2,00M | 1,32M | 675k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (4,93M). Melhor lucro seguro: Were Hyenas (2,36M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | 4,93M | 2,44M | 780k | 1,66M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (28%) | 4,90M | 3,03M | 670k | 2,36M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 4,32M | 2,56M | 955k | 1,61M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (19%) | 4,15M | 1,73M | 309k | 1,42M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (26%) | 3,85M | 2,35M | 729k | 1,62M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (24%) | 3,73M | 1,87M | 665k | 1,21M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (25%) | 3,34M | 1,59M | 670k | 924k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 3,00M | 1,82M | 667k | 1,15M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (32%) | 2,94M | 1,69M | 889k | 806k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (32%) | 2,73M | 1,52M | 852k | 672k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (30%) | 2,40M | 1,47M | 720k | 755k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (37%) | 2,34M | 1,34M | 1,12M | 220k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (35%) | 2,32M | 1,52M | 1,02M | 501k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (24%) | 2,31M | 1,57M | 685k | 888k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (20%) | 2,10M | 1,27M | 409k | 862k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (28%) | 1,94M | 1,17M | 582k | 584k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (41%) | 5,11M | 2,04M | 1,30M | 742k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Nagas (5,28M). Melhor lucro seguro: Were Hyenas (2,50M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (38%) | 5,28M | 2,11M | 1,29M | 817k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (26%) | 5,10M | 3,16M | 653k | 2,50M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (21%) | 4,97M | 2,46M | 752k | 1,71M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | 4,60M | 2,73M | 962k | 1,77M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (18%) | 4,21M | 1,75M | 306k | 1,45M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (24%) | 4,03M | 2,45M | 725k | 1,72M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (22%) | 3,81M | 1,91M | 650k | 1,26M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (24%) | 3,44M | 1,64M | 658k | 980k | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (33%) | 3,05M | 1,85M | 649k | 1,20M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (30%) | 3,04M | 1,75M | 882k | 869k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (29%) | 2,81M | 1,57M | 842k | 728k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (28%) | 2,50M | 1,54M | 717k | 819k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (33%) | 2,41M | 1,58M | 1,02M | 561k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (34%) | 2,41M | 1,38M | 1,10M | 273k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (22%) | 2,35M | 1,60M | 669k | 936k | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (19%) | 2,17M | 1,31M | 400k | 908k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (26%) | 2,00M | 1,20M | 573k | 630k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Nagas (5,44M). Melhor lucro seguro: Were Hyenas (2,60M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (36%) | 5,44M | 2,17M | 1,28M | 889k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (24%) | 5,21M | 3,23M | 627k | 2,60M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (20%) | 5,18M | 2,56M | 744k | 1,82M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 4,77M | 2,83M | 955k | 1,87M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (17%) | 4,38M | 1,83M | 302k | 1,52M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (23%) | 4,14M | 2,52M | 710k | 1,81M | 4,6 | Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (21%) | 3,92M | 1,97M | 636k | 1,33M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (22%) | 3,54M | 1,69M | 647k | 1,04M | 4,4 | Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (30%) | 3,17M | 1,92M | 643k | 1,27M | 4,7 | Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (28%) | 3,14M | 1,81M | 874k | 934k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (27%) | 2,89M | 1,61M | 829k | 781k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (26%) | 2,54M | 1,56M | 698k | 866k | 3,5 | Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (32%) | 2,49M | 1,42M | 1,09M | 330k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (30%) | 2,46M | 1,61M | 998k | 613k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (20%) | 2,45M | 1,67M | 662k | 1,01M | 3,4 | Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (18%) | 2,22M | 1,34M | 389k | 951k | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (24%) | 2,05M | 1,24M | 562k | 676k | 2,3 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Nagas (5,59M). Melhor lucro seguro: Were Hyenas (2,66M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (33%) | 5,59M | 2,23M | 1,27M | 965k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (19%) | 5,33M | 2,64M | 728k | 1,91M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (22%) | 5,26M | 3,25M | 596k | 2,66M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (33%) | 4,88M | 2,89M | 936k | 1,96M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (16%) | 4,57M | 1,91M | 302k | 1,60M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (39%) | 2,23M | 360k | 1,27M | -906k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -446k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (78%) | 3,94M | 2,50M | 2,64M | -141k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -6k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (61%) | 3,62M | 2,21M | 1,64M | 579k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (58%) | 2,73M | 1,59M | 1,65M | -65k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 3k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (75%) | 2,64M | 1,67M | 2,56M | -895k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -399k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (58%) | 2,37M | 1,20M | 1,98M | -779k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -343k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (66%) | 1,68M | 925k | 2,36M | -1,43M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -784k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (88%) | 3,40M | 2,30M | 2,69M | -387k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -105k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (104%) | 3,15M | 2,50M | 3,41M | -907k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -373k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (88%) | 3,06M | 1,63M | 3,28M | -1,65M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -758k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Nagas (5,71M). Melhor lucro seguro: Were Hyenas (2,70M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (31%) | 5,71M | 2,28M | 1,25M | 1,03M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (17%) | 5,43M | 2,69M | 709k | 1,98M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (21%) | 5,27M | 3,26M | 564k | 2,70M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (31%) | 4,98M | 2,96M | 920k | 2,04M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (15%) | 4,73M | 1,97M | 299k | 1,67M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (36%) | 2,29M | 369k | 1,26M | -890k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -437k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (73%) | 4,02M | 2,55M | 2,62M | -69k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 38k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (57%) | 3,71M | 2,26M | 1,62M | 643k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (59%) | 3,48M | 2,03M | 2,13M | -103k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 40k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (71%) | 2,70M | 1,70M | 2,54M | -836k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -367k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (55%) | 2,44M | 1,24M | 1,98M | -740k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -314k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (62%) | 1,72M | 946k | 2,34M | -1,39M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -756k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (83%) | 3,49M | 2,36M | 2,68M | -317k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -62k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (97%) | 3,24M | 2,58M | 3,41M | -835k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -330k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (83%) | 3,14M | 1,67M | 3,27M | -1,60M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -726k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Nagas (5,96M). Melhor lucro seguro: Were Hyenas (2,66M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (29%) | 5,96M | 2,38M | 1,24M | 1,14M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (16%) | 5,75M | 2,85M | 725k | 2,12M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (20%) | 5,17M | 3,20M | 539k | 2,66M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (29%) | 5,16M | 3,06M | 911k | 2,15M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (14%) | 4,64M | 1,93M | 283k | 1,65M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (34%) | 2,35M | 380k | 1,25M | -866k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -419k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (69%) | 4,15M | 2,64M | 2,60M | 35k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: 96k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (54%) | 3,81M | 2,33M | 1,61M | 723k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (56%) | 3,61M | 2,10M | 2,14M | -34k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 82k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (78%) | 3,60M | 2,43M | 2,66M | -229k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -11k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (67%) | 2,79M | 1,76M | 2,55M | -785k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -335k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (51%) | 2,49M | 1,26M | 1,95M | -692k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -286k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (58%) | 1,77M | 975k | 2,34M | -1,36M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -737k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (82%) | 3,44M | 1,83M | 3,53M | -1,70M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -689k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (92%) | 3,33M | 2,65M | 3,38M | -728k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -273k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Nagas (6,14M). Melhor lucro seguro: Were Hyenas (2,77M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (28%) | 6,14M | 2,45M | 1,23M | 1,22M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (15%) | 5,89M | 2,92M | 709k | 2,21M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (19%) | 5,32M | 3,29M | 520k | 2,77M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (27%) | 5,26M | 3,12M | 893k | 2,23M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (13%) | 4,69M | 1,95M | 279k | 1,67M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (32%) | 2,41M | 390k | 1,24M | -848k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -403k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (65%) | 4,25M | 2,70M | 2,58M | 114k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 4: 157k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (51%) | 3,92M | 2,40M | 1,60M | 797k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (53%) | 3,71M | 2,16M | 2,13M | 33k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 122k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (74%) | 3,70M | 2,50M | 2,65M | -152k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 35k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Difícil (78%) | 3,55M | 1,89M | 3,54M | -1,65M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -659k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (59%) | 2,98M | 1,51M | 2,36M | -845k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -257k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (63%) | 2,86M | 1,80M | 2,52M | -721k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -299k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (55%) | 1,82M | 1,00M | 2,32M | -1,32M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -707k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (87%) | 3,42M | 2,72M | 3,36M | -644k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -226k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Nagas (6,19M). Melhor lucro seguro: Were Hyenas (2,83M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (26%) | 6,19M | 2,47M | 1,20M | 1,27M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (15%) | 5,98M | 2,96M | 687k | 2,28M | 5,6 | Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (26%) | 5,47M | 3,24M | 890k | 2,35M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (18%) | 5,36M | 3,32M | 490k | 2,83M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (13%) | 4,69M | 1,95M | 276k | 1,68M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (31%) | 2,47M | 398k | 1,22M | -826k | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -386k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (62%) | 4,36M | 2,77M | 2,57M | 195k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro com puxadas de até 4: 231k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (48%) | 4,02M | 2,46M | 1,59M | 869k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (50%) | 3,81M | 2,22M | 2,12M | 101k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: 164k/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (70%) | 3,80M | 2,57M | 2,64M | -73k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: 83k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Difícil (74%) | 3,63M | 1,94M | 3,51M | -1,58M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -623k/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (56%) | 3,06M | 1,55M | 2,34M | -790k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -229k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (60%) | 2,95M | 1,86M | 2,52M | -660k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -263k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (52%) | 1,87M | 1,03M | 2,32M | -1,29M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -679k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (83%) | 3,53M | 2,81M | 3,37M | -562k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -181k/h |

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
