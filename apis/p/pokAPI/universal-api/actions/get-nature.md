# PokéAPI: Get Nature

Retrieves details for a nature from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-nature/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-nature/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "natureId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-nature/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "natureId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `natureId` | string | yes | Identifier for the requested Nature record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "decreased_stat": "string",
      "hates_flavor": "string",
      "id": 1,
      "increased_stat": "string",
      "likes_flavor": "string",
      "move_battle_style_preferences": [
        {}
      ],
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "pokeathlon_stat_changes": [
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
| `decreased_stat` | string |  |
| `hates_flavor` | string |  |
| `id` | number |  |
| `increased_stat` | string |  |
| `likes_flavor` | string |  |
| `move_battle_style_preferences` | array<object> |  |
| `name` | string |  |
| `names` | array<object> |  |
| `pokeathlon_stat_changes` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET nature/:natureId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-nature.md) for the provider-specific parameters and requirements.

