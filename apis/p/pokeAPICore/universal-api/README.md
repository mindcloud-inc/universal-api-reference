# <img src="https://images.mindcloud.co/apps/icons/500px-poke-ball-icon_1777905434331.png" alt="PokeAPI Core logo" width="28" height="28"> PokeAPI Core: Universal API

Access the public PokeAPI v2 catalog of Pokemon, species, abilities, types, moves, items, berries, evolution chains, generations, Pokedexes, regions, and locations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pokeAPICore/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pokeapi.co/
- **Vendor API docs:** https://pokeapi.co/docs/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Ability](actions/get-ability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-ability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idOrName": "1"
  }
}'
```

## Actions (24)

### Ability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ability](actions/get-ability.md) | read | Retrieves an ability from PokeAPI Core. |
| [List Abilities](actions/list-abilities.md) | read | Retrieves a page of abilities from PokeAPI Core. |

### Berry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Berry](actions/get-berry.md) | read | Retrieves a berry from PokeAPI Core. |
| [List Berries](actions/list-berries.md) | read | Retrieves a page of berries from PokeAPI Core. |

### Evolution Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evolution Chain](actions/get-evolution-chain.md) | read | Retrieves an evolution chain from PokeAPI Core. |
| [List Evolution Chains](actions/list-evolution-chains.md) | read | Retrieves a page of evolution chains from PokeAPI Core. |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation](actions/get-generation.md) | read | Retrieves a generation from PokeAPI Core. |
| [List Generations](actions/list-generations.md) | read | Retrieves a page of generations from PokeAPI Core. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves an item from PokeAPI Core. |
| [List Items](actions/list-items.md) | read | Retrieves a page of items from PokeAPI Core. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves a location from PokeAPI Core. |
| [List Locations](actions/list-locations.md) | read | Retrieves a page of locations from PokeAPI Core. |

### Move

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move](actions/get-move.md) | read | Retrieves a move from PokeAPI Core. |
| [List Moves](actions/list-moves.md) | read | Retrieves a page of moves from PokeAPI Core. |

### Pokedex

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokedex](actions/get-pokedex.md) | read | Retrieves a Pokedex from PokeAPI Core. |
| [List Pokedexes](actions/list-pokedexes.md) | read | Retrieves a page of Pokedexes from PokeAPI Core. |

### Pokemon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon](actions/get-pokemon.md) | read | Retrieves a Pokemon from PokeAPI Core. |
| [List Pokemon](actions/list-pokemon.md) | read | Retrieves a page of Pokemon from PokeAPI Core. |

### Pokemon Species

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Species](actions/get-pokemon-species.md) | read | Retrieves a Pokemon species from PokeAPI Core. |
| [List Pokemon Species](actions/list-pokemon-species.md) | read | Retrieves a page of Pokemon species from PokeAPI Core. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [Get Region](actions/get-region.md) | read | Retrieves a region from PokeAPI Core. |
| [List Regions](actions/list-regions.md) | read | Retrieves a page of regions from PokeAPI Core. |

### Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Type](actions/get-type.md) | read | Retrieves a type from PokeAPI Core. |
| [List Types](actions/list-types.md) | read | Retrieves a page of types from PokeAPI Core. |

