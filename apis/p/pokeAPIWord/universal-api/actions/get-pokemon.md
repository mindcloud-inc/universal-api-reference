# PokeAPI Word: Get Pokemon

Retrieves details for a Pokemon from PokeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Word `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pokemonId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pokemonId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pokemonId` | string | yes | Identifier for the requested Pokemon record. Use an ID or name, such as 1 or bulbasaur. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abilities": [
        {}
      ],
      "base_experience": 1,
      "height": 1,
      "id": 1,
      "name": "Ava Chen",
      "sprites": {},
      "types": [
        {}
      ],
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abilities` | array<object> |  |
| `base_experience` | number |  |
| `height` | number |  |
| `id` | number |  |
| `name` | string |  |
| `sprites` | object |  |
| `types` | array<object> |  |
| `weight` | number |  |

## Native endpoint

Through the native PokeAPI Word API, this operation is `GET pokemon/[:pokemonId]` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokemon.md) for the provider-specific parameters and requirements.

