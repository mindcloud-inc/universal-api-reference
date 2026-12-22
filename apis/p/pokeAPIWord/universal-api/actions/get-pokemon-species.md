# PokeAPI Word: Get Pokemon Species

Retrieves Pokemon species details from PokeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon-species/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Word `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon-species/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pokemonSpeciesId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon-species/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pokemonSpeciesId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pokemonSpeciesId` | string | yes | Identifier for the requested Pokemon species. Use an ID or name, such as 1 or bulbasaur. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base_happiness": 1,
      "capture_rate": 1,
      "color": {},
      "evolution_chain": {},
      "flavor_text_entries": [
        {}
      ],
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base_happiness` | number |  |
| `capture_rate` | number |  |
| `color` | object |  |
| `evolution_chain` | object |  |
| `flavor_text_entries` | array<object> |  |
| `id` | number |  |
| `name` | string |  |

## Native endpoint

Through the native PokeAPI Word API, this operation is `GET pokemon-species/[:pokemonSpeciesId]` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokemon-species.md) for the provider-specific parameters and requirements.

