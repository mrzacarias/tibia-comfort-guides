# Hunts instanciadas do King Aslan: knight (dezembro de 2026)

O King Aslan (um servidor Open Tibia no cliente 15.25) tem **hunts instanciadas**: cópias privadas de hunts reais, um menu por faixa de level. Ninguém divide o respawn com você. Este guia estima quanto um knight solo faz em cada uma, de 50 em 50 levels, com o mesmo modelo dos [guias públicos de knight](../README.md), calibrado com uma hunt testada (veja Hunts testadas). Mais hunts testadas deixam os números melhores.

## Resumo
- Melhor Raw XP por hora entre as instâncias que o knight típico aguenta com segurança: 50: 459k (Stonerefiner); 100: 1,38M (Ravenous Lava Lurker); 150: 1,61M (Hero Fortress); 200: 1,80M (Hero Fortress); 250: 2,88M (Asura Mirror); 300: 3,35M (Asura Mirror); 400: 4,10M (Winter Court); 500: 5,87M (Winter Court); 600: 6,12M (Winter Court); 800: 7,03M (Nagas); 1000: 7,73M (Nagas).
- **Perigo:** algumas instâncias batem mais forte do que o knight típico da faixa aguenta. Elas continuam nas tabelas, marcadas como **Difícil** ou **Mortal**: um set melhor, imbuements de proteção, mais levels ou um time resolvem.
- **O macro que os números usam** (o macro helper do King Aslan):
  - Dois ou mais monstros: `exori gran` > `exori scu` > `exori mas`. Abaixo do level 90 (sem `exori gran` ainda) o `exori` entra no lugar. Num A/B testado no level 300 (instância de Heroes), o `exori mas` no terceiro slot matou 11% mais rápido que o `exori min`.
  - Um monstro: `exori ico scu` > `exori gran ico`.
  - Cura: `exura ico` com 90% de vida, `exura gran ico` com 70%, great health potion com 50%, great mana potion com 60% de mana. As magias saem assim que ficam prontas e as potions pagam o resto, sem limite, então **o Lucro/h pode ser negativo**.
- **O Blood Rage (`utito tempo`) não entra nos números.** Na hunt de Heroes testada ele deu uns **15% a mais de kills e Raw XP** e **uns 25% a mais de lucro** (as lutas acabam antes, então menos magias e mana potions por kill), mas **uns 50% a mais de cura**: você leva 15% a mais de dano. Ligue enquanto a cura estiver confortável; troque para o Protector (`utamo tempo`) quando um box der errado.
- **Espada de duas mãos depois do Combat Mastery (mais ou menos level 300, 250 pontos da Roda no quarto dele).** O Combat Mastery dá 1% de dano a cada 14% de vida que falta no alvo (12% e 10% nos estágios 2 e 3), **dobrado com arma de duas mãos**: uns +7% numa kill em vez de +3,6% no estágio 1, +10% em vez de +5% no estágio 3. Espadas de duas mãos também batem mais forte. Você abre mão do lado do escudo: a redução de dano com pouca vida do Combat Mastery (dobrada com escudo), o Battle Healing (triplicado com escudo), e o Shield Slam (`exori scu`) e o Shield Bash (`exori ico scu`), que precisam de escudo. Macro então: `exori gran` > `exori` > `exori mas` com dois ou mais, `exori gran ico` > `exori ico` com um. Antes do Combat Mastery o escudo é a escolha mais segura. **Os números continuam com espada de uma mão e escudo** (todas as hunts testadas usaram).
- **O loot conta só o preço de NPC.** O Market do King Aslan é pequeno e os preços são bem diferentes dos do Global, então só conta o que os NPCs pagam. Itens que nenhum NPC compra contam zero: vendê-los no Market aumenta o Lucro/h. O King Aslan dropa **o dobro** do loot do Global, e o Loot/h conta isso.
- **Calibrado com hunts reais:** o modelo matou 2,4 vezes mais devagar que um knight testado no level 235 (sword 91) e 2,9 vezes mais devagar no level 300 (sword 97; tirando o Blood Rage), com o macro soltando magia a cada 2 segundos, loot em área, instância privada cheia. O guia usa a média das duas, 2,6: kills, XP, loot e supplies por hora são 2,6 vezes os do modelo, até onde o respawn deixa, então os números ficam um pouco altos perto do 235 e um pouco baixos perto do 300. Os supplies por kill caem para 92%.
- **Raw XP** é a experiência base dos monstros, antes da rate de experiência do King Aslan e de qualquer bônus.

## Como os números são feitos
- **A instância** é modelada como a hunt real que ela copia: monstros e spawns do mapa open-source do Canary, com link no tibiamaps.io em cada nome. A cópia do King Aslan pode ter só uma parte dela; as Notas dizem os monstros principais, então confira no jogo.
- **O personagem** é o knight típico dos guias públicos: o equipamento e a curva de skill deles abaixo do level 500, e a partir do 500 um knight 500+ comprado, com espada elemental escolhida para os monstros. Kit: Basic Vampirism e dois Basic Voids (capacete e arma). Roda do Destino: augment do Groundshaker (cooldown do `exori mas` de 8 para 6 segundos) a partir do 100, Combat Mastery a partir do 300.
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

Melhor XP segura: Stonerefiner (459k). Melhor lucro seguro: Stonerefiner (222k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (36%) | 459k | 330k | 108k | 222k | 3,3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (27%) | 429k | 0 | 131k | -131k | 1 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki) |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (23%) | 240k | 73k | 80k | -7k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Difícil (68%) | 638k | 336k | 403k | -67k | 3,5 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18%; mais lucro um grupo por vez: -39k/h |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Difícil (75%) | 461k | 236k | 183k | 53k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (380%) | 1,13M | 699k | 1,26M | -558k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28%; mais lucro um grupo por vez: -496k/h |

Sem números aqui: Gazer Spectre.

## Levels 100–150

Melhor XP segura: Ravenous Lava Lurker (1,38M). Melhor lucro seguro: Hero Fortress (356k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (19%) | 1,38M | 0 | 574k | -574k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -72k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (38%) | 1,37M | 721k | 365k | 356k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (15%) | 625k | 449k | 113k | 336k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (35%) | 594k | 304k | 187k | 117k | 3,0 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (9%) | 301k | 92k | 82k | 9k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Mortal (183%) | 2,13M | 1,32M | 1,21M | 106k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |

Sem números aqui: Gazer Spectre.

## Levels 150–200

Melhor XP segura: Hero Fortress (1,61M). Melhor lucro seguro: Hero Fortress (528k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (23%) | 1,61M | 851k | 323k | 528k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (26%) | 1,10M | 536k | 268k | 268k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (27%) | 704k | 360k | 145k | 215k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (9%) | 702k | 505k | 103k | 402k | 3,3 | Stonerefiner 100% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (11%) | 487k | 0 | 109k | -109k | 1,9 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -35k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (5%) | 340k | 104k | 77k | 26k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (60%) | 1,74M | 1,30M | 756k | 545k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Mortal (87%) | 997k | 538k | 1,16M | -620k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -348k/h |

Sem números aqui: Burster Spectre.

## Levels 200–250

Melhor XP segura: Hero Fortress (1,80M). Melhor lucro seguro: Hero Fortress (647k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (16%) | 1,80M | 950k | 303k | 647k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (19%) | 1,23M | 600k | 261k | 339k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Stonerefiner](https://tibiamaps.io/map#33055,32012,11:2) | 50 | Seguro (6%) | 844k | 607k | 92k | 514k | 3,3 | Stonerefiner 100% |
| [Ancient Scarab](https://tibiamaps.io/map#33375,32649,12:2) | 50 | Seguro (20%) | 819k | 419k | 132k | 287k | 3,9 | Scarab 51%, Ancient Scarab 30%, Bonebeast 19% |
| [Ravenous Lava Lurker](https://tibiamaps.io/map#33949,32164,14:2) | 50 | Seguro (8%) | 552k | 0 | 93k | -93k | 2,0 | Ravenous Lava Lurker 100%; quase não dropa nada (estatísticas de loot do TibiaWiki); mais lucro um grupo por vez: -20k/h |
| [Cyclop Edron](https://tibiamaps.io/map#33251,31698,7:2) | 50 | Seguro (3%) | 393k | 120k | 71k | 49k | 3,3 | Cyclops 42%, Cyclops Drone 36%, Cyclops Smith 22% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Difícil (44%) | 1,96M | 1,47M | 704k | 766k | 3,1 | Werelion 51%, Werelioness 49% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (64%) | 1,16M | 625k | 1,12M | -495k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -265k/h |

Sem números aqui: Burster Spectre.

## Levels 250–300

Melhor XP segura: Asura Mirror (2,88M). Melhor lucro seguro: Iksupan (996k).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (39%) | 2,88M | 1,20M | 630k | 569k | 2,9 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (35%) | 2,06M | 1,54M | 663k | 876k | 3,1 | Werelion 51%, Werelioness 49% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (13%) | 1,84M | 969k | 284k | 686k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (38%) | 1,76M | 1,06M | 885k | 172k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17%; mais lucro um grupo por vez: 207k/h |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (16%) | 1,71M | 1,33M | 338k | 996k | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (37%) | 1,41M | 475k | 660k | -185k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (15%) | 1,25M | 611k | 246k | 365k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (37%) | 1,10M | 716k | 352k | 364k | 1,6 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (79%) | 3,40M | 2,10M | 1,17M | 929k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (58%) | 3,32M | 1,64M | 1,42M | 220k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (74%) | 3,24M | 1,97M | 1,47M | 499k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 601k/h |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Difícil (47%) | 2,63M | 1,31M | 1,11M | 194k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (77%) | 1,88M | 843k | 1,57M | -728k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -339k/h |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Difícil (52%) | 1,82M | 874k | 1,41M | -538k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: -157k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (51%) | 1,79M | 1,14M | 447k | 694k | 1,7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (75%) | 1,58M | 801k | 2,21M | -1,41M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -669k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (51%) | 1,23M | 663k | 1,09M | -431k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -223k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (54%) | 73k | 37k | 1,42M | -1,39M | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 35%, Gazer Spectre 31%, Arachnophobica 27%; recebe 43% do dano físico: uma arma elemental ajuda; mais lucro com puxadas de até 2: -1,34M/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (122%) | 4,43M | 1,77M | 2,78M | -1,01M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -761k/h |

## Levels 300–350

Melhor XP segura: Asura Mirror (3,35M). Melhor lucro seguro: Iksupan (1,09M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (40%) | 3,35M | 1,39M | 615k | 780k | 3,4 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (39%) | 2,88M | 1,43M | 1,05M | 382k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (40%) | 2,22M | 1,44M | 812k | 633k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (29%) | 2,17M | 1,63M | 596k | 1,03M | 3,1 | Werelion 51%, Werelioness 49% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (36%) | 2,05M | 1,23M | 902k | 324k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17%; mais lucro um grupo por vez: 350k/h |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (11%) | 1,96M | 1,03M | 257k | 775k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (13%) | 1,79M | 1,39M | 305k | 1,09M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (31%) | 1,57M | 529k | 619k | -90k | 1,4 | Sphinx 56%, Crypt Warden 44% |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (12%) | 1,29M | 628k | 217k | 411k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (36%) | 1,18M | 565k | 617k | -52k | 1,2 | Adult Goanna 32%, Young Goanna 24%, Manticore 22% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (67%) | 3,69M | 2,24M | 1,60M | 648k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 853k/h |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Difícil (48%) | 3,64M | 1,80M | 1,36M | 446k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (65%) | 3,57M | 2,21M | 1,08M | 1,13M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (64%) | 2,10M | 940k | 1,52M | -583k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -247k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Difícil (43%) | 1,92M | 1,23M | 398k | 831k | 1,7 | Fury 100% |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (62%) | 1,75M | 886k | 2,15M | -1,27M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -588k/h |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Difícil (42%) | 1,38M | 743k | 1,06M | -313k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -147k/h |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Difícil (53%) | 83k | 41k | 918k | -877k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Gazer Spectre 42%, Ripper Spectre 26%, Arachnophobica 20%; recebe 33% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -329k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (101%) | 4,82M | 1,93M | 2,69M | -759k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -576k/h |

## Levels 350–400

Melhor XP segura: Winter Court (3,85M). Melhor lucro seguro: Iksupan (1,24M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (39%) | 3,85M | 1,91M | 1,32M | 587k | 4,3 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (38%) | 3,68M | 1,53M | 612k | 921k | 4,1 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (38%) | 3,40M | 1,69M | 1,15M | 541k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (36%) | 2,69M | 905k | 1,21M | -304k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: -28k/h |
| [Were Lions](https://tibiamaps.io/map#33086,32309,11:2) | 150 | Seguro (39%) | 2,47M | 1,85M | 617k | 1,23M | 3,5 | Werelion 51%, Werelioness 49% |
| [Roshamuul](https://tibiamaps.io/map#33551,32549,7:2) | 250 | Seguro (35%) | 2,42M | 1,57M | 799k | 776k | 2,9 | Frazzlemaw 79%, Silencer 14%, Shock Head 7% |
| [Undead Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (30%) | 2,23M | 1,34M | 891k | 445k | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Undead Dragon 27%, Nightmare 20%, Dark Torturer 17% |
| [Goanna](https://tibiamaps.io/map#33929,31576,7:2) | 250 | Seguro (37%) | 2,18M | 1,04M | 1,33M | -282k | 2,0 | **mais de uma potion por segundo: não dá para caçar assim**; Adult Goanna 32%, Young Goanna 24%, Manticore 22%; mais lucro um grupo por vez: 16k/h |
| [Fury Oramond](https://tibiamaps.io/map#33666,31924,7:2) | 250 | Seguro (37%) | 2,14M | 1,36M | 404k | 961k | 1,7 | Fury 100% |
| [Hero Fortress](https://tibiamaps.io/map#33322,31607,10:2) | 50 | Seguro (9%) | 2,11M | 1,11M | 256k | 859k | 4,6 | Vicious Squire 24%, Renegade Knight 23%, Vile Grandmaster 18% |
| [Iksupan](https://tibiamaps.io/map#32727,32876,7:2) | 250 | Seguro (11%) | 1,99M | 1,55M | 307k | 1,24M | 2,9 | Iks Chuka 36%, Iks Aucar 31%, Iks Pututu 23% |
| [Ripper Spectre](https://tibiamaps.io/map#32712,32242,10:2) | 150 | Seguro (36%) | 1,49M | 803k | 1,04M | -241k | 2,9 | **mais de uma potion por segundo: não dá para caçar assim**; Ripper Spectre 59%, Arachnophobica 41%; mais lucro um grupo por vez: -96k/h |
| [West Oramond](https://tibiamaps.io/map#33527,31940,7:2) | 150 | Seguro (10%) | 1,42M | 690k | 215k | 476k | 2,6 | Glooth Blob 54%, Devourer 31%, Blood Beast 8% |
| [Buried Cathedral](https://tibiamaps.io/map#33618,32546,13:2) | 250 | Seguro (36%) | 79k | 41k | 451k | -411k | 2,0 | Gazer Spectre 47%, Ripper Spectre 26%, Arachnophobica 20%; recebe 36% do dano físico: uma arma elemental ajuda |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (57%) | 3,98M | 2,42M | 1,59M | 830k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,03M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (56%) | 3,89M | 2,41M | 1,08M | 1,33M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [Kilmaresh](https://tibiamaps.io/map#33838,31617,4:2) | 250 | Difícil (55%) | 2,24M | 1,01M | 1,51M | -500k | 2,6 | **mais de uma potion por segundo: não dá para caçar assim**; Burning Gladiator 39%, Priestess of the Wild Sun 31%, Black Sphinx Acolyte 20%; mais lucro um grupo por vez: -192k/h |
| [Flimsy](https://tibiamaps.io/map#33494,31433,8:2) | 250 | Difícil (53%) | 1,89M | 956k | 2,16M | -1,20M | 2,7 | **mais de uma potion por segundo: não dá para caçar assim**; Flimsy Lost Soul 59%, Mean Lost Soul 41%; recebe 48% do dano físico: uma arma elemental ajuda; mais lucro um grupo por vez: -540k/h |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Mortal (86%) | 5,16M | 2,06M | 2,65M | -592k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -447k/h |

## Levels 400–450

Melhor XP segura: Winter Court (4,10M). Melhor lucro seguro: Were Lions (1,35M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (36%) | 4,10M | 2,03M | 1,31M | 720k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (36%) | 3,92M | 1,63M | 592k | 1,04M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (37%) | 3,20M | 1,53M | 1,25M | 278k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (36%) | 3,05M | 1,53M | 1,07M | 461k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (40%) | 2,52M | 1,52M | 975k | 549k | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (38%) | 2,45M | 1,67M | 1,51M | 163k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 246k/h |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (40%) | 2,43M | 1,36M | 1,37M | -17k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro um grupo por vez: 152k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (39%) | 1,72M | 989k | 801k | 188k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 1,41M | 847k | 654k | 193k | 1,4 | Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 1,12M | 737k | 736k | 403 | 1,5 | Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (75%) | 5,39M | 2,15M | 2,62M | -465k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -349k/h |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Difícil (50%) | 4,11M | 2,50M | 1,54M | 964k | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,16M/h |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Difícil (49%) | 3,95M | 2,44M | 1,02M | 1,43M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Werehyaena 72%, Werehyaena Shaman 28% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (54%) | 3,83M | 2,27M | 1,51M | 760k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (51%) | 2,85M | 1,72M | 1,21M | 507k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (65%) | 2,56M | 1,46M | 2,61M | -1,14M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -516k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Difícil (49%) | 2,54M | 1,56M | 1,54M | 18k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13%; mais lucro um grupo por vez: 101k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 450–500

Melhor XP segura: Winter Court (5,08M). Melhor lucro seguro: Were Lions (1,44M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (40%) | 5,08M | 2,51M | 1,53M | 984k | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (40%) | 4,10M | 2,50M | 1,31M | 1,19M | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,27M/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (32%) | 4,01M | 1,67M | 552k | 1,12M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (40%) | 3,93M | 1,97M | 1,32M | 653k | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (39%) | 3,69M | 1,76M | 1,36M | 397k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Summer Court](https://tibiamaps.io/map#33693,32207,7:2) | 250 | Seguro (29%) | 3,66M | 1,82M | 1,07M | 747k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Summer Rearguard 75%, Insane Siren 13%, Thanatursus 7% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (39%) | 2,90M | 1,62M | 1,58M | 32k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26%; mais lucro um grupo por vez: 212k/h |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (36%) | 2,63M | 1,59M | 947k | 640k | 2,5 | **mais de uma potion por segundo: não dá para caçar assim**; Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (34%) | 2,53M | 1,73M | 1,46M | 263k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7%; mais lucro um grupo por vez: 307k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (40%) | 2,31M | 1,39M | 1,24M | 148k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27%; mais lucro um grupo por vez: 257k/h |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (40%) | 2,08M | 1,36M | 1,57M | -207k | 2,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 56k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (34%) | 1,80M | 1,03M | 777k | 257k | 1,5 | Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 1,77M | 1,09M | 917k | 171k | 2,1 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (67%) | 5,48M | 2,19M | 2,53M | -341k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22%; mais lucro um grupo por vez: -257k/h |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Difícil (47%) | 3,96M | 2,35M | 1,47M | 881k | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Difícil (45%) | 2,95M | 1,79M | 1,18M | 607k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Difícil (57%) | 2,69M | 1,54M | 2,58M | -1,04M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: -457k/h |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 500–550

Melhor XP segura: Winter Court (5,87M). Melhor lucro seguro: Were Hyenas (1,95M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (31%) | 5,87M | 2,91M | 1,20M | 1,71M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (35%) | 4,77M | 2,90M | 1,17M | 1,73M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,84M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (32%) | 4,73M | 2,37M | 1,09M | 1,29M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (33%) | 4,54M | 2,16M | 1,17M | 993k | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (39%) | 4,52M | 2,68M | 1,24M | 1,44M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (25%) | 4,43M | 1,85M | 380k | 1,47M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (36%) | 4,34M | 2,68M | 732k | 1,95M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (40%) | 4,13M | 2,38M | 1,64M | 742k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (33%) | 3,57M | 1,99M | 1,43M | 561k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 3,41M | 2,06M | 945k | 1,12M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (40%) | 3,28M | 2,02M | 1,30M | 719k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (31%) | 3,15M | 2,15M | 1,23M | 919k | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (27%) | 3,10M | 1,87M | 752k | 1,12M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (37%) | 3,05M | 2,00M | 1,75M | 251k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 399k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (37%) | 2,86M | 1,73M | 1,10M | 621k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (37%) | 2,73M | 1,56M | 1,69M | -137k | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (54%) | 6,18M | 2,47M | 2,10M | 374k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 550–600

Melhor XP segura: Winter Court (5,99M). Melhor lucro seguro: Were Hyenas (2,03M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (28%) | 5,99M | 2,96M | 1,15M | 1,81M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (31%) | 4,89M | 2,98M | 1,14M | 1,84M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 1,94M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (29%) | 4,86M | 2,44M | 1,05M | 1,38M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (30%) | 4,67M | 2,23M | 1,14M | 1,08M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 4,63M | 2,75M | 1,21M | 1,54M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (23%) | 4,57M | 1,90M | 352k | 1,55M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (38%) | 4,44M | 2,56M | 1,68M | 872k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Were Hyenas](https://tibiamaps.io/map#33156,32524,11:2) | 50 | Seguro (33%) | 4,39M | 2,72M | 688k | 2,03M | 5,6 | Werehyaena 72%, Werehyaena Shaman 28% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (38%) | 3,79M | 2,11M | 1,47M | 643k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (32%) | 3,49M | 2,11M | 911k | 1,20M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (38%) | 3,37M | 1,93M | 2,04M | -119k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 91k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (36%) | 3,35M | 2,06M | 1,26M | 803k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (28%) | 3,24M | 2,21M | 1,20M | 1,01M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (24%) | 3,20M | 1,93M | 728k | 1,20M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (34%) | 3,12M | 2,05M | 1,71M | 340k | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 450k/h |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (33%) | 2,94M | 1,77M | 1,07M | 699k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (49%) | 6,42M | 2,56M | 2,08M | 482k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 600–650

Melhor XP segura: Winter Court (6,12M). Melhor lucro seguro: Were Hyenas (2,12M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (25%) | 6,12M | 3,03M | 1,11M | 1,92M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (29%) | 5,05M | 3,07M | 1,11M | 1,96M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,06M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (26%) | 4,96M | 2,49M | 1,02M | 1,47M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (28%) | 4,78M | 2,28M | 1,11M | 1,17M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (32%) | 4,75M | 2,82M | 1,18M | 1,64M | 3,3 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (21%) | 4,57M | 1,90M | 336k | 1,57M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (28%) | 4,56M | 1,54M | 1,20M | 341k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 445k/h |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (35%) | 4,56M | 2,63M | 1,65M | 973k | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (38%) | 4,27M | 2,58M | 1,09M | 1,49M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (35%) | 3,89M | 2,17M | 1,44M | 732k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (40%) | 3,56M | 2,03M | 2,09M | -60k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 153k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (33%) | 3,46M | 2,13M | 1,24M | 891k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (38%) | 3,36M | 2,20M | 1,79M | 414k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 503k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (26%) | 3,32M | 2,27M | 1,17M | 1,10M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (22%) | 3,27M | 1,98M | 699k | 1,28M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (31%) | 3,03M | 1,83M | 1,05M | 778k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (45%) | 6,49M | 2,59M | 2,02M | 572k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 650–700

Melhor XP segura: Winter Court (6,27M). Melhor lucro seguro: Were Hyenas (2,22M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (23%) | 6,27M | 3,11M | 1,07M | 2,03M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (40%) | 5,91M | 3,50M | 1,48M | 2,02M | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (24%) | 5,08M | 2,55M | 983k | 1,57M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (26%) | 5,08M | 3,09M | 1,06M | 2,04M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,13M/h |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (25%) | 4,90M | 2,34M | 1,08M | 1,26M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (32%) | 4,69M | 2,70M | 1,62M | 1,08M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (19%) | 4,66M | 1,94M | 321k | 1,62M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (26%) | 4,61M | 1,55M | 1,15M | 408k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 496k/h |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (35%) | 4,40M | 2,66M | 1,06M | 1,60M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (32%) | 3,99M | 2,22M | 1,40M | 820k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (37%) | 3,68M | 2,10M | 2,06M | 41k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 219k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (30%) | 3,52M | 2,17M | 1,19M | 975k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (35%) | 3,42M | 2,24M | 1,74M | 503k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro um grupo por vez: 556k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (24%) | 3,42M | 2,33M | 1,14M | 1,20M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (20%) | 3,37M | 2,04M | 674k | 1,36M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (28%) | 3,12M | 1,88M | 1,02M | 861k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Difícil (41%) | 6,58M | 2,63M | 1,96M | 669k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 700–750

Melhor XP segura: Nagas (6,75M). Melhor lucro seguro: Were Hyenas (2,32M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (38%) | 6,75M | 2,70M | 1,93M | 766k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (21%) | 6,31M | 3,12M | 1,02M | 2,10M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (38%) | 6,20M | 3,68M | 1,47M | 2,21M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (24%) | 5,25M | 3,20M | 1,03M | 2,16M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,25M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (22%) | 5,17M | 2,60M | 945k | 1,65M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (24%) | 5,01M | 2,39M | 1,05M | 1,34M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (30%) | 4,83M | 2,78M | 1,59M | 1,19M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (24%) | 4,72M | 1,59M | 1,11M | 480k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 543k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (18%) | 4,70M | 1,96M | 312k | 1,65M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (33%) | 4,46M | 2,70M | 1,02M | 1,68M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (29%) | 4,09M | 2,28M | 1,37M | 908k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (34%) | 3,78M | 2,16M | 2,02M | 135k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 280k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (28%) | 3,64M | 2,24M | 1,17M | 1,07M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (33%) | 3,53M | 2,31M | 1,72M | 596k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23%; mais lucro com puxadas de até 3: 621k/h |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (22%) | 3,48M | 2,37M | 1,10M | 1,28M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (19%) | 3,46M | 2,09M | 649k | 1,44M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (26%) | 3,21M | 1,94M | 995k | 941k | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 750–800

Melhor XP segura: Nagas (6,89M). Melhor lucro seguro: Were Hyenas (2,39M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (36%) | 6,89M | 2,75M | 1,89M | 864k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (20%) | 6,49M | 3,22M | 989k | 2,23M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (35%) | 6,38M | 3,78M | 1,44M | 2,34M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (23%) | 5,36M | 3,26M | 996k | 2,27M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,35M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (21%) | 5,28M | 2,65M | 909k | 1,74M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Cobra Bastion](https://tibiamaps.io/map#33301,32647,7:2) | 400 | Seguro (22%) | 5,13M | 2,45M | 1,01M | 1,43M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Cobra Assassin 43%, Cobra Scout 38%, Cobra Vizier 19% |
| [Fire Library](https://tibiamaps.io/map#32675,32713,12:2) | 400 | Seguro (28%) | 4,97M | 2,86M | 1,57M | 1,30M | 3,1 | **mais de uma potion por segundo: não dá para caçar assim**; Rage Squid 41%, Burning Book 38%, Guardian of Tales 14% |
| [Catacombs](https://tibiamaps.io/map#33867,31444,9:2) | 250 | Seguro (22%) | 4,83M | 1,63M | 1,08M | 554k | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Sphinx 56%, Crypt Warden 44%; mais lucro um grupo por vez: 584k/h |
| [Asura Mirror](https://tibiamaps.io/map#32953,32685,7:2) | 250 | Seguro (17%) | 4,83M | 2,01M | 298k | 1,71M | 4,3 | Dawnfire Asura 40%, Midnight Asura 31%, Hellspawn 28% |
| [Plague Seal](https://tibiamaps.io/map#33226,31446,13:2) | 400 | Seguro (30%) | 4,60M | 2,78M | 995k | 1,79M | 4,7 | **mais de uma potion por segundo: não dá para caçar assim**; Grimeleech 45%, Plaguesmith 41%, Hellflayer 14% |
| [Ingol -3](https://tibiamaps.io/map#33757,32543,10:2) | 400 | Seguro (27%) | 4,17M | 2,33M | 1,33M | 993k | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Boar Man 31%, Carnivostrich 27%, Liodile 26% |
| [Jugger Seal](https://tibiamaps.io/map#33399,32451,13:2) | 400 | Seguro (32%) | 3,89M | 2,22M | 1,99M | 233k | 3,8 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 40%, Juggernaut 35%, Hellflayer 25%; mais lucro um grupo por vez: 344k/h |
| [Infernal Seal](https://tibiamaps.io/map#33650,32680,14:2) | 400 | Seguro (26%) | 3,70M | 2,28M | 1,13M | 1,15M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Vexclaw 44%, Hellfire Fighter 25%, Hellhound 13% |
| [Falcon Bastion](https://tibiamaps.io/map#33362,31343,7:2) | 400 | Seguro (20%) | 3,59M | 2,45M | 1,07M | 1,38M | 3,4 | **mais de uma potion por segundo: não dá para caçar assim**; Falcon Knight 49%, Falcon Paladin 43%, Sandcrawler 7% |
| [Ingol -2](https://tibiamaps.io/map#33757,32543,7:2) | 400 | Seguro (30%) | 3,59M | 2,35M | 1,67M | 683k | 3,6 | **mais de uma potion por segundo: não dá para caçar assim**; Rhindeer 35%, Crape Man 33%, Harpy 23% |
| [Energy Library](https://tibiamaps.io/map#32446,32772,12:2) | 400 | Seguro (18%) | 3,54M | 2,14M | 620k | 1,52M | 2,5 | Energetic Book 39%, Knowledge Elemental 23%, Brain Squid 22% |
| [Ice Library](https://tibiamaps.io/map#32549,32596,14:2) | 400 | Seguro (24%) | 3,30M | 1,99M | 964k | 1,02M | 2,3 | **mais de uma potion por segundo: não dá para caçar assim**; Icecold Book 45%, Squid Warden 28%, Animated Feather 27% |

Sem números aqui: Pumin Seal, Undead Seal.

## Levels 800–850

Melhor XP segura: Nagas (7,03M). Melhor lucro seguro: True Asura (2,45M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (33%) | 7,03M | 2,81M | 1,84M | 963k | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (19%) | 6,63M | 3,28M | 947k | 2,33M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (33%) | 6,49M | 3,85M | 1,39M | 2,45M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (23%) | 5,45M | 3,32M | 1,05M | 2,27M | 4,9 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,45M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (19%) | 5,42M | 2,72M | 879k | 1,84M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (39%) | 3,74M | 603k | 2,47M | -1,87M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -884k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (78%) | 6,18M | 3,93M | 5,10M | -1,17M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -503k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (61%) | 5,73M | 3,50M | 3,08M | 421k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (58%) | 4,43M | 2,58M | 3,23M | -654k | 4,0 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -355k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (75%) | 4,38M | 2,77M | 5,21M | -2,44M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -1,12M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (58%) | 3,96M | 2,01M | 4,00M | -1,99M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -909k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (66%) | 2,84M | 1,56M | 4,91M | -3,35M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,86M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (88%) | 5,56M | 3,76M | 5,39M | -1,64M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -691k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (104%) | 5,12M | 4,07M | 6,86M | -2,79M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -1,26M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (88%) | 5,06M | 2,70M | 6,71M | -4,01M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,89M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 850–900

Melhor XP segura: Nagas (7,13M). Melhor lucro seguro: True Asura (2,56M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (31%) | 7,13M | 2,85M | 1,80M | 1,05M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (17%) | 6,72M | 3,33M | 907k | 2,42M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (31%) | 6,59M | 3,91M | 1,35M | 2,56M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (20%) | 5,53M | 3,37M | 918k | 2,45M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,53M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (18%) | 5,51M | 2,76M | 843k | 1,92M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (36%) | 3,83M | 618k | 2,45M | -1,83M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -862k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (73%) | 6,29M | 3,99M | 5,03M | -1,04M | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -419k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (57%) | 5,85M | 3,58M | 3,04M | 534k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (59%) | 5,53M | 3,22M | 4,12M | -901k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -283k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (71%) | 4,48M | 2,82M | 5,15M | -2,33M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -1,06M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (55%) | 4,08M | 2,07M | 3,99M | -1,92M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -849k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (62%) | 2,90M | 1,60M | 4,86M | -3,27M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,80M/h |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Mortal (83%) | 5,70M | 3,85M | 5,36M | -1,51M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -612k/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (97%) | 5,26M | 4,19M | 6,84M | -2,66M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -1,18M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (83%) | 5,19M | 2,76M | 6,67M | -3,90M | 3,2 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,83M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 900–950

Melhor XP segura: Nagas (7,53M). Melhor lucro seguro: True Asura (2,78M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (29%) | 7,53M | 3,01M | 1,80M | 1,20M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (16%) | 7,15M | 3,54M | 931k | 2,61M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (29%) | 7,00M | 4,15M | 1,37M | 2,78M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (19%) | 5,86M | 3,57M | 937k | 2,63M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,69M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (17%) | 5,79M | 2,91M | 853k | 2,05M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (34%) | 3,96M | 639k | 2,43M | -1,79M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -825k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (69%) | 6,58M | 4,18M | 5,05M | -876k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -318k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (54%) | 6,09M | 3,72M | 3,04M | 677k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (78%) | 5,92M | 4,00M | 5,36M | -1,36M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -521k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (56%) | 5,76M | 3,36M | 4,15M | -790k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -209k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (67%) | 4,66M | 2,94M | 5,19M | -2,25M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -1,00M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (51%) | 4,19M | 2,12M | 3,96M | -1,84M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -794k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (58%) | 3,00M | 1,65M | 4,88M | -3,22M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,77M/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Mortal (82%) | 5,69M | 3,04M | 7,24M | -4,20M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,76M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (92%) | 5,46M | 4,34M | 6,83M | -2,49M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -1,08M/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 950–1000

Melhor XP segura: Nagas (7,69M). Melhor lucro seguro: True Asura (2,89M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (28%) | 7,69M | 3,07M | 1,77M | 1,30M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (15%) | 7,27M | 3,60M | 891k | 2,71M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (27%) | 7,11M | 4,22M | 1,33M | 2,89M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (16%) | 5,95M | 2,99M | 825k | 2,16M | 5,1 | **mais de uma potion por segundo: não dá para caçar assim**; Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (18%) | 5,94M | 3,62M | 897k | 2,72M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,77M/h |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (32%) | 4,06M | 655k | 2,40M | -1,75M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -788k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (65%) | 6,72M | 4,27M | 5,01M | -736k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -229k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (51%) | 6,25M | 3,82M | 3,02M | 804k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (74%) | 6,07M | 4,10M | 5,33M | -1,22M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -433k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (53%) | 5,90M | 3,44M | 4,11M | -673k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -133k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Difícil (78%) | 5,88M | 3,13M | 7,23M | -4,10M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,70M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (59%) | 4,99M | 2,53M | 4,78M | -2,25M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -736k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (63%) | 4,76M | 3,00M | 5,13M | -2,12M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -927k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (55%) | 3,08M | 1,69M | 4,83M | -3,14M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,71M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (87%) | 5,59M | 4,45M | 6,78M | -2,33M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -985k/h |

Sem números aqui: Crypt PT, Crypt Solo.

## Levels 1000+

Melhor XP segura: Nagas (7,73M). Melhor lucro seguro: True Asura (3,04M).

| Instância | A partir do level | Perigo | Raw XP/h | Loot/h | Supplies/h | Lucro/h | Box | Notas |
|---|---|---|---|---|---|---|---|---|
| [Nagas](https://tibiamaps.io/map#33623,32764,8:2) | 250 | Seguro (26%) | 7,73M | 3,09M | 1,70M | 1,38M | 6,2 | **mais de uma potion por segundo: não dá para caçar assim**; Naga Warrior 45%, Makara 33%, Naga Archer 22% |
| [Winter Court](https://tibiamaps.io/map#33698,32127,7:2) | 250 | Seguro (15%) | 7,35M | 3,64M | 845k | 2,80M | 5,6 | **mais de uma potion por segundo: não dá para caçar assim**; Crazed Winter Vanguard 44%, Crazed Winter Rearguard 39%, Thanatursus 10% |
| [True Asura](https://tibiamaps.io/map#32812,32755,9:2) | 400 | Seguro (26%) | 7,32M | 4,34M | 1,30M | 3,04M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; True Midnight Asura 29%, Hellspawn 24%, True Dawnfire Asura 23% |
| [Prison -3](https://tibiamaps.io/map#33575,32418,10:2) | 250 | Seguro (17%) | 6,06M | 3,69M | 863k | 2,83M | 4,6 | **mais de uma potion por segundo: não dá para caçar assim**; Demon Outcast 49%, Dark Torturer 24%, Energy Elemental 15%; mais lucro com puxadas de até 3: 2,88M/h |
| [Nimmersatt's Dragons](https://tibiamaps.io/map#33213,31068,14:2) | 400 | Seguro (15%) | 6,02M | 3,02M | 785k | 2,24M | 5,1 | Dragolisk 40%, Wardragon 35%, Mega Dragon 25% |
| [Mirrored Nightmare](https://tibiamaps.io/map#33887,31189,10:2) | 800 | Seguro (31%) | 4,15M | 669k | 2,37M | -1,70M | 1,9 | **mais de uma potion por segundo: não dá para caçar assim**; Mirror Image 73%, Distorted Phantom 14%, Many Faces 13%; mais lucro um grupo por vez: -747k/h |
| [Gnomprona Crystal Enigma](https://tibiamaps.io/map#33732,32887,14:2) | 800 | Difícil (62%) | 6,88M | 4,37M | 4,96M | -595k | 6,5 | **mais de uma potion por segundo: não dá para caçar assim**; Noxious Ripptor 26%, Mercurial Menace 24%, Mantosaurus 23%; mais lucro um grupo por vez: -139k/h |
| [Gnomprona Monster Graveyard](https://tibiamaps.io/map#33602,32821,14:2) | 800 | Difícil (48%) | 6,39M | 3,90M | 2,98M | 929k | 4,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sulphur Spouter 31%, Undertaker 23%, Sulphider 16% |
| [Ebb and Flow](https://tibiamaps.io/map#33894,31020,8:2) | 800 | Difícil (70%) | 6,22M | 4,20M | 5,28M | -1,08M | 4,8 | **mais de uma potion por segundo: não dá para caçar assim**; Turbulent Elemental 38%, Bony Sea Devil 30%, Capricious Phantom 27%; mais lucro um grupo por vez: -343k/h |
| [Gnomprona Sparkling Pools](https://tibiamaps.io/map#33556,32961,14:2) | 800 | Difícil (50%) | 6,05M | 3,53M | 4,08M | -553k | 5,5 | **mais de uma potion por segundo: não dá para caçar assim**; Gore Horn 28%, Hulking Prehemoth 28%, Gorerilla 22%; mais lucro um grupo por vez: -55k/h |
| [Rotten Blood - Putrefactory](https://tibiamaps.io/map#34100,31688,14:2) | 800 | Difícil (74%) | 6,01M | 3,20M | 7,16M | -3,96M | 3,5 | **mais de uma potion por segundo: não dá para caçar assim**; Sopping Carcass 35%, Oozing Carcass 30%, Meandering Mushroom 28%; mais lucro um grupo por vez: -1,63M/h |
| [Rotten Blood - Darklight Core](https://tibiamaps.io/map#34118,31880,14:2) | 800 | Difícil (56%) | 5,11M | 2,59M | 4,73M | -2,14M | 3,0 | **mais de uma potion por segundo: não dá para caçar assim**; Walking Pillar 34%, Darklight Striker 28%, Darklight Matter 25%; mais lucro um grupo por vez: -679k/h |
| [Rotten Blood - Gloom Pillars](https://tibiamaps.io/map#33810,31824,14:2) | 800 | Difícil (60%) | 4,90M | 3,09M | 5,10M | -2,01M | 2,8 | **mais de uma potion por segundo: não dá para caçar assim**; Darklight Construct 33%, Darklight Emitter 31%, Wandering Pillar 23%; mais lucro um grupo por vez: -855k/h |
| [Rotten Blood - Jaded Roots](https://tibiamaps.io/map#33842,31664,14:2) | 800 | Difícil (52%) | 3,17M | 1,75M | 4,82M | -3,07M | 2,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mycobiontic Beetle 38%, Oozing Corpus 26%, Bloated Man-Maggot 25%; mais lucro um grupo por vez: -1,65M/h |
| [Rotten Wasteland](https://tibiamaps.io/map#33975,31044,11:2) | 800 | Mortal (83%) | 5,76M | 4,58M | 6,77M | -2,19M | 4,4 | **mais de uma potion por segundo: não dá para caçar assim**; Mould Phantom 42%, Rotten Golem 37%, Branchy Crawler 21%; mais lucro um grupo por vez: -905k/h |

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
