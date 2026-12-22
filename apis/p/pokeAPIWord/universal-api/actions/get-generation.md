# PokeAPI Word: Get Generation

Retrieves details for a generation from PokeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-generation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Word `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-generation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "generationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-generation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "generationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `generationId` | string | yes | Identifier for the requested generation. Use an ID or name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abilities": [
        {}
      ],
      "id": 1,
      "main_region": {},
      "moves": [
        {}
      ],
      "name": "Ava Chen",
      "pokemon_species": [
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
| `abilities` | array<object> |  |
| `id` | number |  |
| `main_region` | object |  |
| `moves` | array<object> |  |
| `name` | string |  |
| `pokemon_species` | array<object> |  |

## Native endpoint

Through the native PokeAPI Word API, this operation is `GET generation/[:generationId]` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-generation.md) for the provider-specific parameters and requirements.

