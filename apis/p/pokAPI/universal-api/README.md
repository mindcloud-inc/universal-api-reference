# <img src="https://images.mindcloud.co/apps/icons/pok-api_1776177965785.png" alt="PokéAPI logo" width="28" height="28"> PokéAPI: Universal API

Public REST wrapper for PokéAPI v2, covering the full public Pokémon resource catalog for read-only lookup and listing workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pokAPI/latest
- **Actions:** 99
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pokeapi.co/
- **Vendor API docs:** https://pokeapi.co/docs/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pokemon](actions/list-pokemon.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/list-pokemon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (99)

### Ability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ability](actions/get-ability.md) | read | Retrieves details for an ability from PokéAPI. |
| [List Ability](actions/list-ability.md) | read | Retrieves abilities from PokéAPI. |

### Api Meta

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Meta](actions/get-api-meta.md) | read | Retrieves PokéAPI deployment metadata. |

### Api Resources

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Resources](actions/get-api-resources.md) | read | Retrieves PokéAPI resource endpoints. |

### Berry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Berry](actions/get-berry.md) | read | Retrieves details for a berry from PokéAPI. |
| [List Berry](actions/list-berry.md) | read | Retrieves berries from PokéAPI. |

### Berry Firmness

| Action | Operation | Description |
| --- | --- | --- |
| [Get Berry Firmness](actions/get-berry-firmness.md) | read | Retrieves details for a berry firmness from PokéAPI. |
| [List Berry Firmness](actions/list-berry-firmness.md) | read | Retrieves berry firmnesses from PokéAPI. |

### Berry Flavor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Berry Flavor](actions/get-berry-flavor.md) | read | Retrieves details for a berry flavor from PokéAPI. |
| [List Berry Flavor](actions/list-berry-flavor.md) | read | Retrieves berry flavors from PokéAPI. |

### Characteristic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Characteristic](actions/get-characteristic.md) | read | Retrieves details for a characteristic from PokéAPI. |
| [List Characteristic](actions/list-characteristic.md) | read | Retrieves characteristics from PokéAPI. |

### Contest Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contest Effect](actions/get-contest-effect.md) | read | Retrieves details for a contest effect from PokéAPI. |
| [List Contest Effect](actions/list-contest-effect.md) | read | Retrieves contest effects from PokéAPI. |

### Contest Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contest Type](actions/get-contest-type.md) | read | Retrieves details for a contest type from PokéAPI. |
| [List Contest Type](actions/list-contest-type.md) | read | Retrieves contest types from PokéAPI. |

### Egg Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Egg Group](actions/get-egg-group.md) | read | Retrieves details for an egg group from PokéAPI. |
| [List Egg Group](actions/list-egg-group.md) | read | Retrieves egg groups from PokéAPI. |

### Encounter Condition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Encounter Condition](actions/get-encounter-condition.md) | read | Retrieves details for an encounter condition from PokéAPI. |
| [List Encounter Condition](actions/list-encounter-condition.md) | read | Retrieves encounter conditions from PokéAPI. |

### Encounter Condition Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Encounter Condition Value](actions/get-encounter-condition-value.md) | read | Retrieves details for an encounter condition value from PokéAPI. |
| [List Encounter Condition Value](actions/list-encounter-condition-value.md) | read | Retrieves encounter condition values from PokéAPI. |

### Encounter Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Encounter Method](actions/get-encounter-method.md) | read | Retrieves details for an encounter method from PokéAPI. |
| [List Encounter Method](actions/list-encounter-method.md) | read | Retrieves encounter methods from PokéAPI. |

### Evolution Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evolution Chain](actions/get-evolution-chain.md) | read | Retrieves details for an evolution chain from PokéAPI. |
| [List Evolution Chain](actions/list-evolution-chain.md) | read | Retrieves evolution chains from PokéAPI. |

### Evolution Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Get Evolution Trigger](actions/get-evolution-trigger.md) | read | Retrieves details for an evolution trigger from PokéAPI. |
| [List Evolution Trigger](actions/list-evolution-trigger.md) | read | Retrieves evolution triggers from PokéAPI. |

### Gender

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gender](actions/get-gender.md) | read | Retrieves details for a gender from PokéAPI. |
| [List Gender](actions/list-gender.md) | read | Retrieves genders from PokéAPI. |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation](actions/get-generation.md) | read | Retrieves details for a generation from PokéAPI. |
| [List Generation](actions/list-generation.md) | read | Retrieves generations from PokéAPI. |

### Growth Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Growth Rate](actions/get-growth-rate.md) | read | Retrieves details for a growth rate from PokéAPI. |
| [List Growth Rate](actions/list-growth-rate.md) | read | Retrieves growth rates from PokéAPI. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves details for an item from PokéAPI. |
| [List Item](actions/list-item.md) | read | Retrieves items from PokéAPI. |

### Item Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Attribute](actions/get-item-attribute.md) | read | Retrieves details for an item attribute from PokéAPI. |
| [List Item Attribute](actions/list-item-attribute.md) | read | Retrieves item attributes from PokéAPI. |

### Item Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Category](actions/get-item-category.md) | read | Retrieves details for an item category from PokéAPI. |
| [List Item Category](actions/list-item-category.md) | read | Retrieves item categories from PokéAPI. |

### Item Fling Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Fling Effect](actions/get-item-fling-effect.md) | read | Retrieves details for an item fling effect from PokéAPI. |
| [List Item Fling Effect](actions/list-item-fling-effect.md) | read | Retrieves item fling effects from PokéAPI. |

### Item Pocket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Pocket](actions/get-item-pocket.md) | read | Retrieves details for an item pocket from PokéAPI. |
| [List Item Pocket](actions/list-item-pocket.md) | read | Retrieves item pockets from PokéAPI. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Get Language](actions/get-language.md) | read | Retrieves details for a language from PokéAPI. |
| [List Language](actions/list-language.md) | read | Retrieves languages from PokéAPI. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves details for a location from PokéAPI. |
| [List Location](actions/list-location.md) | read | Retrieves locations from PokéAPI. |

### Location Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location Area](actions/get-location-area.md) | read | Retrieves details for a location area from PokéAPI. |
| [List Location Area](actions/list-location-area.md) | read | Retrieves location areas from PokéAPI. |

### Machine

| Action | Operation | Description |
| --- | --- | --- |
| [Get Machine](actions/get-machine.md) | read | Retrieves details for a machine from PokéAPI. |
| [List Machine](actions/list-machine.md) | read | Retrieves machines from PokéAPI. |

### Move

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move](actions/get-move.md) | read | Retrieves details for a move from PokéAPI. |
| [List Move](actions/list-move.md) | read | Retrieves moves from PokéAPI. |

### Move Ailment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move Ailment](actions/get-move-ailment.md) | read | Retrieves details for a move ailment from PokéAPI. |
| [List Move Ailment](actions/list-move-ailment.md) | read | Retrieves move ailments from PokéAPI. |

### Move Battle Style

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move Battle Style](actions/get-move-battle-style.md) | read | Retrieves details for a move battle style from PokéAPI. |
| [List Move Battle Style](actions/list-move-battle-style.md) | read | Retrieves move battle styles from PokéAPI. |

### Move Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move Category](actions/get-move-category.md) | read | Retrieves details for a move category from PokéAPI. |
| [List Move Category](actions/list-move-category.md) | read | Retrieves move categories from PokéAPI. |

### Move Damage Class

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move Damage Class](actions/get-move-damage-class.md) | read | Retrieves details for a move damage class from PokéAPI. |
| [List Move Damage Class](actions/list-move-damage-class.md) | read | Retrieves move damage classes from PokéAPI. |

### Move Learn Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move Learn Method](actions/get-move-learn-method.md) | read | Retrieves details for a move learn method from PokéAPI. |
| [List Move Learn Method](actions/list-move-learn-method.md) | read | Retrieves move learn methods from PokéAPI. |

### Move Target

| Action | Operation | Description |
| --- | --- | --- |
| [Get Move Target](actions/get-move-target.md) | read | Retrieves details for a move target from PokéAPI. |
| [List Move Target](actions/list-move-target.md) | read | Retrieves move targets from PokéAPI. |

### Nature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Nature](actions/get-nature.md) | read | Retrieves details for a nature from PokéAPI. |
| [List Nature](actions/list-nature.md) | read | Retrieves natures from PokéAPI. |

### Pal Park Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pal Park Area](actions/get-pal-park-area.md) | read | Retrieves details for a pal park area from PokéAPI. |
| [List Pal Park Area](actions/list-pal-park-area.md) | read | Retrieves pal park areas from PokéAPI. |

### Pokeathlon Stat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokeathlon Stat](actions/get-pokeathlon-stat.md) | read | Retrieves details for a pokeathlon stat from PokéAPI. |
| [List Pokeathlon Stat](actions/list-pokeathlon-stat.md) | read | Retrieves pokeathlon stats from PokéAPI. |

### Pokedex

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokedex](actions/get-pokedex.md) | read | Retrieves details for a pokedex from PokéAPI. |
| [List Pokedex](actions/list-pokedex.md) | read | Retrieves pokedexes from PokéAPI. |

### Pokemon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon](actions/get-pokemon.md) | read | Retrieves details for a pokemon from PokéAPI. |
| [List Pokemon](actions/list-pokemon.md) | read | Retrieves pokemon from PokéAPI. |

### Pokemon Color

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Color](actions/get-pokemon-color.md) | read | Retrieves details for a pokemon color from PokéAPI. |
| [List Pokemon Color](actions/list-pokemon-color.md) | read | Retrieves pokemon colors from PokéAPI. |

### Pokemon Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Form](actions/get-pokemon-form.md) | read | Retrieves details for a pokemon form from PokéAPI. |
| [List Pokemon Form](actions/list-pokemon-form.md) | read | Retrieves pokemon forms from PokéAPI. |

### Pokemon Habitat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Habitat](actions/get-pokemon-habitat.md) | read | Retrieves details for a pokemon habitat from PokéAPI. |
| [List Pokemon Habitat](actions/list-pokemon-habitat.md) | read | Retrieves pokemon habitats from PokéAPI. |

### Pokemon Shape

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Shape](actions/get-pokemon-shape.md) | read | Retrieves details for a pokemon shape from PokéAPI. |
| [List Pokemon Shape](actions/list-pokemon-shape.md) | read | Retrieves pokemon shapes from PokéAPI. |

### Pokemon Species

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Species](actions/get-pokemon-species.md) | read | Retrieves details for a pokemon species from PokéAPI. |
| [List Pokemon Species](actions/list-pokemon-species.md) | read | Retrieves pokemon species from PokéAPI. |

### Pokemonencounterlocationarea

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pokemon Encounters](actions/get-pokemon-encounters.md) | read | Retrieves pokemon encounter locations from PokéAPI. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [Get Region](actions/get-region.md) | read | Retrieves details for a region from PokéAPI. |
| [List Region](actions/list-region.md) | read | Retrieves regions from PokéAPI. |

### Stat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stat](actions/get-stat.md) | read | Retrieves details for a stat from PokéAPI. |
| [List Stat](actions/list-stat.md) | read | Retrieves stats from PokéAPI. |

### Super Contest Effect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Super Contest Effect](actions/get-super-contest-effect.md) | read | Retrieves details for a super contest effect from PokéAPI. |
| [List Super Contest Effect](actions/list-super-contest-effect.md) | read | Retrieves super contest effects from PokéAPI. |

### Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Type](actions/get-type.md) | read | Retrieves details for a type from PokéAPI. |
| [List Type](actions/list-type.md) | read | Retrieves types from PokéAPI. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Version](actions/get-version.md) | read | Retrieves details for a version from PokéAPI. |
| [List Version](actions/list-version.md) | read | Retrieves versions from PokéAPI. |

### Version Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Version Group](actions/get-version-group.md) | read | Retrieves details for a version group from PokéAPI. |
| [List Version Group](actions/list-version-group.md) | read | Retrieves version groups from PokéAPI. |

