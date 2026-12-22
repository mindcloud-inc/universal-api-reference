# PokéAPI: Get Pokemon

Retrieves details for a pokemon from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokemon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokemon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokemon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pId` | string | yes | Identifier for the requested Pokemon record. |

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
      "cries": {},
      "forms": [
        {}
      ],
      "game_indices": [
        {}
      ],
      "height": 1,
      "held_items": [
        {}
      ],
      "id": 1,
      "is_default": true,
      "location_area_encounters": "string",
      "moves": [
        {}
      ],
      "name": "Ava Chen",
      "order": 1,
      "past_abilities": [
        {}
      ],
      "past_stats": [
        {}
      ],
      "past_types": [
        {}
      ],
      "species": {},
      "sprites": {},
      "stats": [
        {}
      ],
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
| `cries` | object |  |
| `forms` | array<object> |  |
| `game_indices` | array<object> |  |
| `height` | number |  |
| `held_items` | array<object> |  |
| `id` | number |  |
| `is_default` | boolean |  |
| `location_area_encounters` | string |  |
| `moves` | array<object> |  |
| `name` | string |  |
| `order` | number |  |
| `past_abilities` | array<object> |  |
| `past_stats` | array<object> |  |
| `past_types` | array<object> |  |
| `species` | object |  |
| `sprites` | object |  |
| `stats` | array<object> |  |
| `types` | array<object> |  |
| `weight` | number |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET pokemon/:pId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokemon.md) for the provider-specific parameters and requirements.

