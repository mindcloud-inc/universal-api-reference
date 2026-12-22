# PokéAPI: Get Pokedex

Retrieves details for a pokedex from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokedex/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokedex/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pokedexId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokedex/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pokedexId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pokedexId` | string | yes | Identifier for the requested Pokedex record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "descriptions": [
        {}
      ],
      "id": 1,
      "is_main_series": true,
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "pokemon_entries": [
        {}
      ],
      "region": "string",
      "version_groups": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `descriptions` | array<object> |  |
| `id` | number |  |
| `is_main_series` | boolean |  |
| `name` | string |  |
| `names` | array<object> |  |
| `pokemon_entries` | array<object> |  |
| `region` | string |  |
| `version_groups` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET pokedex/:pokedexId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokedex.md) for the provider-specific parameters and requirements.

