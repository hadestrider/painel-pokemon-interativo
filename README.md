# Pokédex BI — Painel Pokémon Interativo

Pokédex completa (1.025 Pokémon) em um único `index.html`, com essência de Power BI:
KPIs que recalculam com os filtros, segmentações (slicers) por geração e tipo,
busca, gráficos de barras por geração e por tipo, ficha com arte oficial e stats
base reais, cadeia de evolução clicável, botão **EVOLUIR** com animação e
comparação VS entre dois Pokémon.

## Como funciona

- Dados ao vivo da [PokéAPI](https://pokeapi.co/) (`/pokemon?limit=1025`),
  artes oficiais do repositório `PokeAPI/sprites`.
- Grade renderizada em lotes de 60 com rolagem infinita e imagens lazy;
  detalhes (tipos/stats) buscados sob demanda e guardados em cache na memória.
- Filtro por tipo usa o endpoint `/type/{tipo}`; evolução usa
  `pokemon-species` → `evolution-chain`.
- Sem dependências externas além da PokéAPI; basta abrir o `index.html`
  (requer internet para os dados e artes).

## Aviso

Projeto de fã, sem afiliação com Nintendo, Game Freak ou The Pokémon Company.
