# <img src="https://images.mindcloud.co/apps/icons/poke-apiword_1777904999359.png" alt="PokeAPI Word logo" width="28" height="28"> PokeAPI Word: Universal API

Public REST wrapper for PokeAPI v2, covering read-only Pokemon lookup and catalog workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pokeAPIWord/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pokeapi.co/
- **Vendor API docs:** https://pokeapi.co/docs/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Ability](actions/get-ability.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-ability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "abilityId": "string"
  }
}'
```

## Actions (24)

### Ability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ability](actions/get-ability.md) | read | Retrieves details for an ability from PokeAPI. |

### Api Resources

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Resources](actions/get-api-resources.md) | read | Retrieves available API resources from PokeAPI. |

### Berry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Berry](actions/get-berry.md) | read | Retrieves details for a berry from PokeAPI. |

### Egg Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Egg Group](actions/get-egg-group.md) | read | Retrieves egg group details from PokeAPI. |

### Evolution Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evolution Chain](actions/get-evolution-chain.md) | read | Retrieves evolution chain details from PokeAPI. |

### Evolution Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evolution Trigger](actions/get-evolution-trigger.md) | read | Retrieves evolution trigger details from PokeAPI. |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation](actions/get-generation.md) | read | Retrieves details for a generation from PokeAPI. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves details for an item from PokeAPI. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves details for a location from PokeAPI. |

### Location Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location Area](actions/get-location-area.md) | read | Retrieves location area details from PokeAPI. |

### Move

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move](actions/get-move.md) | read | Retrieves details for a move from PokeAPI. |

### Nature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Nature](actions/get-nature.md) | read | Retrieves details for a nature from PokeAPI. |

### Pokedex

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokedex](actions/get-pokedex.md) | read | Retrieves details for a Pokedex from PokeAPI. |

### Pokemon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon](actions/get-pokemon.md) | read | Retrieves details for a Pokemon from PokeAPI. |

### Pokemon Color

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Color](actions/get-pokemon-color.md) | read | Retrieves Pokemon color details from PokeAPI. |

### Pokemon Encounter Location Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Encounters](actions/get-pokemon-encounters.md) | read | Retrieves Pokemon encounter locations from PokeAPI. |

### Pokemon Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Form](actions/get-pokemon-form.md) | read | Retrieves Pokemon form details from PokeAPI. |

### Pokemon Habitat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Habitat](actions/get-pokemon-habitat.md) | read | Retrieves Pokemon habitat details from PokeAPI. |

### Pokemon Species

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Species](actions/get-pokemon-species.md) | read | Retrieves Pokemon species details from PokeAPI. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [Get Region](actions/get-region.md) | read | Retrieves details for a region from PokeAPI. |

### Stat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stat](actions/get-stat.md) | read | Retrieves details for a stat from PokeAPI. |

### Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Type](actions/get-type.md) | read | Retrieves details for a type from PokeAPI. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Version](actions/get-version.md) | read | Retrieves details for a version from PokeAPI. |

### Version Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Version Group](actions/get-version-group.md) | read | Retrieves version group details from PokeAPI. |

