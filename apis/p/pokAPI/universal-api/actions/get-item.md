# PokéAPI: Get Item

Retrieves details for an item from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | string | yes | Identifier for the requested Item record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        {}
      ],
      "baby_trigger_for": "string",
      "category": {},
      "cost": 1,
      "effect_entries": [
        {}
      ],
      "flavor_text_entries": [
        {}
      ],
      "fling_effect": "string",
      "fling_power": "string",
      "game_indices": [
        {}
      ],
      "held_by_pokemon": [
        {}
      ],
      "id": 1,
      "machines": [
        {}
      ],
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "sprites": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | array<object> |  |
| `baby_trigger_for` | string |  |
| `category` | object |  |
| `cost` | number |  |
| `effect_entries` | array<object> |  |
| `flavor_text_entries` | array<object> |  |
| `fling_effect` | string |  |
| `fling_power` | string |  |
| `game_indices` | array<object> |  |
| `held_by_pokemon` | array<object> |  |
| `id` | number |  |
| `machines` | array<object> |  |
| `name` | string |  |
| `names` | array<object> |  |
| `sprites` | object |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET item/:itemId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item.md) for the provider-specific parameters and requirements.

