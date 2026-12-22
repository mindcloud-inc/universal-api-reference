# PokeAPI Core Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model PokeAPI Core expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/list-abilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## PokeAPI Core actions that support pagination

- [List Abilities](actions/list-abilities.md)
- [List Berries](actions/list-berries.md)
- [List Evolution Chains](actions/list-evolution-chains.md)
- [List Generations](actions/list-generations.md)
- [List Items](actions/list-items.md)
- [List Locations](actions/list-locations.md)
- [List Moves](actions/list-moves.md)
- [List Pokedexes](actions/list-pokedexes.md)
- [List Pokemon](actions/list-pokemon.md)
- [List Pokemon Species](actions/list-pokemon-species.md)
- [List Regions](actions/list-regions.md)
- [List Types](actions/list-types.md)
