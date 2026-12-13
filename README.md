# Pokédex BI — Painel Pokémon Interativo

Pokédex completa (1.025 Pokémon) em um único `index.html`, com essência de Power BI:
KPIs que recalculam com os filtros, segmentações (slicers) por geração, **região**
e tipo, **ordenação por Número, Nome, HP, Ataque, Defesa, Ataque Especial,
Defesa Especial, Velocidade ou BST** (stats maiores primeiro, com selo do stat
no card), busca, gráficos de barras por geração e por tipo, ficha com arte
oficial e stats base reais, cadeia de evolução clicável, botão **EVOLUIR** com
animação e comparação VS entre dois Pokémon.

## Regiões

Kanto, Johto, Hoenn, Sinnoh, Unova, Kalos, Alola, Galar (#0810–#0898),
**Hisui** (#0899–#0905, espécies introduzidas em Legends: Arceus) e Paldea.
As formas hisuianas (e outras formas regionais) não fazem parte da Pokédex
nacional de 1.025 espécies, por isso não aparecem como entradas próprias.

## Como funciona

- Lista, tipos, detalhes e evolução ao vivo da [PokéAPI](https://pokeapi.co/)
  (`/pokemon?limit=1025`, `/type/{tipo}`, `pokemon-species` →
  `evolution-chain`), artes oficiais do repositório `PokeAPI/sprites`.
- **Ordenação por stat sem custo de rede:** os stats base reais dos 1.025
  Pokémon vieram do CSV oficial do repositório da PokéAPI
  (`data/v2/csv/pokemon_stats.csv`, mesma base da API) e estão embutidos no
  HTML em formato compacto
  (~19 KB, `HP,ATK,DEF,Sp.ATK,Sp.DEF,SPD` por Pokémon). Ordenar por HP,
  Ataque etc. é instantâneo e não bloqueia a renderização inicial — sem
  disparar 1.025 requisições no navegador. O KPI "Mais forte no filtro"
  também usa esse dataset e é exato para qualquer filtro.
- Grade renderizada em lotes de 60 com rolagem infinita e imagens lazy;
  detalhes (tipos/habilidades) buscados sob demanda e guardados em cache
  na memória.
- Sem dependências externas além da PokéAPI; basta abrir o `index.html`
  (requer internet para a lista, detalhes e artes).

## Aviso

Projeto de fã, sem afiliação com Nintendo, Game Freak ou The Pokémon Company.
