# PokéAPI: Get Type

Retrieves details for a type from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "typeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "typeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `typeId` | string | yes | Identifier for the requested Type record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "damage_relations": {},
      "game_indices": [
        {}
      ],
      "generation": {},
      "id": 1,
      "move_damage_class": {},
      "moves": [
        {}
      ],
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "past_damage_relations": [
        {}
      ],
      "pokemon": [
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
| `damage_relations` | object |  |
| `game_indices` | array<object> |  |
| `generation` | object |  |
| `id` | number |  |
| `move_damage_class` | object |  |
| `moves` | array<object> |  |
| `name` | string |  |
| `names` | array<object> |  |
| `past_damage_relations` | array<object> |  |
| `pokemon` | array<object> |  |
| `sprites` | object |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET type/:typeId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-type.md) for the provider-specific parameters and requirements.

