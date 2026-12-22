# PokéAPI: Get Move

Retrieves details for a move from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-move/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-move/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moveId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-move/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moveId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moveId` | string | yes | Identifier for the requested Move record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accuracy": 1,
      "contest_combos": {},
      "contest_effect": {},
      "contest_type": {},
      "damage_class": {},
      "effect_chance": "string",
      "effect_changes": [
        {}
      ],
      "effect_entries": [
        {}
      ],
      "flavor_text_entries": [
        {}
      ],
      "generation": {},
      "id": 1,
      "learned_by_pokemon": [
        {}
      ],
      "machines": [
        {}
      ],
      "meta": {},
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "past_values": [
        {}
      ],
      "power": 1,
      "pp": 1,
      "priority": 1,
      "stat_changes": [
        {}
      ],
      "super_contest_effect": {},
      "target": {},
      "type": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accuracy` | number |  |
| `contest_combos` | object |  |
| `contest_effect` | object |  |
| `contest_type` | object |  |
| `damage_class` | object |  |
| `effect_chance` | string |  |
| `effect_changes` | array<object> |  |
| `effect_entries` | array<object> |  |
| `flavor_text_entries` | array<object> |  |
| `generation` | object |  |
| `id` | number |  |
| `learned_by_pokemon` | array<object> |  |
| `machines` | array<object> |  |
| `meta` | object |  |
| `name` | string |  |
| `names` | array<object> |  |
| `past_values` | array<object> |  |
| `power` | number |  |
| `pp` | number |  |
| `priority` | number |  |
| `stat_changes` | array<object> |  |
| `super_contest_effect` | object |  |
| `target` | object |  |
| `type` | object |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET move/:moveId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-move.md) for the provider-specific parameters and requirements.

