# PokeAPI Word: Get Pokemon Form

Retrieves Pokemon form details from PokeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Word `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pokemonFormId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-pokemon-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pokemonFormId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pokemonFormId` | string | yes | Identifier for the requested Pokemon form. Use an ID or name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "form_order": 1,
      "id": 1,
      "is_default": true,
      "name": "Ava Chen",
      "order": 1,
      "pokemon": {},
      "types": [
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
| `form_order` | number |  |
| `id` | number |  |
| `is_default` | boolean |  |
| `name` | string |  |
| `order` | number |  |
| `pokemon` | object |  |
| `types` | array<object> |  |

## Native endpoint

Through the native PokeAPI Word API, this operation is `GET pokemon-form/[:pokemonFormId]` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokemon-form.md) for the provider-specific parameters and requirements.

