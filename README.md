# Grimdark Galaxy — mod de fã para Unciv

> **Aviso:** mod de fã, não oficial, sem fins comerciais e sem afiliação com a Games Workshop. Inspirado no clima sombrio de Warhammer 40k, sem arte, imagens, logos nem textos copiados — todos os textos foram escritos para este mod.

Na galáxia sombria, só há guerra. Nove facções disputam mundos no mapa do Unciv, com exércitos terrestres, titãs, psíquicos, monstros e armas Exterminatus.

## Facções jogáveis (9)

- **Imperium da Humanidade** — muralha de carne e aço: infantaria barata de produzir, fé e felicidade. Unidade única: Guarda Imperial de Elite. Construção única: Bastião Imperial.
- **Capítulo Anjos de Aço** — Space Marines: poucos, caros e fortíssimos, manutenção menor. Unidades únicas: Space Marine e Exterminador. Construção: Fortaleza Capitular.
- **Horda Ork** — Waaagh!: crescimento rápido, Boyz baratos e manutenção pela metade. Unidades: Boyz e Nob Ork. Construção: Oficina de Sucata.
- **Mundos Aeldari** — rápidos, psíquicos, ciência e cultura. Unidades: Guerreiro Aspecto e Vidente de Guerra. Construção: Jardim de Ossos.
- **Dinastia Necron** — lentos, duráveis, regeneram vida e pesquisam bem. Unidades: Guerreiro e Imortal Necron. Construção: Pirâmide de Ressurreição.
- **Enxame Tyranid** — fome infinita: crescimento e comida, monstros baratos em massa. Unidades: Hormagaunte, Genestealer e Carnifex. Construção: Ninho de Incubação.
- **Legiões do Caos** — ataque brutal e fé sombria, até Máquina Demônio. Unidades: Marine do Caos, Possuído e Máquina Demônio. Construção: Templo dos Deuses Sombrios.
- **Império Tau** — tiro longo, ciência e comércio pelo Bem Maior. Unidades: Guerreiro do Fogo e Armadura de Batalha. Construção: Centro do Bem Maior.
- **Adeptus Mechanicus** — produção e forjas vivas. Unidades: Skitarii e Onagro. Construção: Templo da Máquina.

## Conteúdo

- **24 tecnologias grimdark** entrelaçadas na árvore a partir da Renascença (Doutrina da Guerra Eterna e Psíquicos de Batalha abrem cedo), até Apoteose Sombria.
- **40 unidades**, maioria terrestre que anda na terra e conquista cidades: infantaria, tanques, andadores, Cavaleiro Imperial, Titã de Guerra, artilharia de cerco, psíquicos, antiaérea, médico de campanha e **naves hover** que voam sobre terra e água.
- **Arma Exterminatus**: Torpedo Exterminatus na mecânica nuclear do jogo, exige o Arsenal Exterminatus e consome Promécio.
- **34 construções**, incluindo maravilhas (Trono Dourado, Catedral do Imperador, Forja-Mundo Primária, Portal Negro), construções de ouro cedo (Mercado de Guerra já com Currency) e uma construção única por facção.
- **5 recursos**: Promécio, Adamantium, Cristais Psíquicos, Biomassa Viva e Relíquias Antigas.
- Doutrina Grimdark (políticas) e 4 promoções temáticas.

## Dificuldade Sandbox

Jogar livre, com bônus visíveis desde o primeiro turno: cada cidade rende +20 de ouro, +10 de ciência, +10 de cultura e +5 de fé/produção/comida por turno; +100% de ouro e +50% de ciência/produção/cultura; mesada de +50 de ouro, +20 de ciência e +20 de cultura por turno; tudo custa 10% do preço; felicidade alta; IA bem enfraquecida; bárbaros quase inofensivos. Construções de ouro exclusivas da Sandbox desde a primeira cidade, como o Mercado de Créditos Grimdark sem tecnologia nenhuma. Só entra em partida nova.

## Instalação

1. Crie no GitHub um repositório público chamado **Grimdark-Galaxy-Unciv-Mod** (vazio, sem README).
2. Depois que os arquivos forem publicados nele, no Unciv vá em **Mods → Download mod from URL** e cole `https://github.com/Ddraig-god/Grimdark-Galaxy-Unciv-Mod`.
3. Crie uma **partida nova**, ative o mod Grimdark Galaxy, escolha sua facção e, se quiser jogar livre, a dificuldade **Sandbox**.
4. As tecnologias grimdark ficam entrelaçadas na árvore a partir da Renascença — procure Doutrina da Guerra Eterna e Psíquicos de Batalha.

## Limitações honestas

- O mapa continua o do Unciv (terra e mar), sem terreno literal de espaço nem arte própria.
- Mod de extensão sobre o ruleset base; fundar cidade continua com o Settler base.
- Validado estruturalmente contra os dados oficiais Vanilla e Gods & Kings; o teste dentro do jogo é seu — se der erro, mande um print.


## Ícones

O mod tem 122 ícones originais desenhados por código (branco sobre fundo
transparente, 100×100, no padrão do Unciv), cobrindo 9 facções, 40 unidades, 34 construções, 24 tecnologias, 5 recursos, 4 promoções e 6 políticas.
Eles ficam em `Images/` (NationIcons, UnitIcons, BuildingIcons, TechIcons,
ResourceIcons, UnitPromotionIcons e PolicyIcons) e empacotados no atlas
`game.png` + `game.atlas` na raiz, que é o que o jogo carrega no Android.
O script `tools/generate_icons.py` regenera tudo e o workflow do GitHub
`.github/workflows/generate-icons.yml` roda ele a cada atualização dos JSONs.
