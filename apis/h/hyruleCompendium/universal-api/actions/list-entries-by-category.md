# Hyrule Compendium: List Entries by Category



```
POST https://connect.mindcloud.co/v2/universal/apps/hyruleCompendium/actions/list-entries-by-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyrule Compendium `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyruleCompendium/actions/list-entries-by-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyruleCompendium/actions/list-entries-by-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | list | yes | Documented compendium category. One of: `0`, `1`, `2`, `3`, `4`. |
| `game` | list | no | Supported game; defaults to Breath of the Wild. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "category": "string",
          "common_locations": [
            "string"
          ],
          "cooking_effect": "string",
          "description": "string",
          "dlc": true,
          "drops": [
            "string"
          ],
          "edible": true,
          "fuse_attack_power": 1,
          "hearts_recovered": 1,
          "id": 1,
          "image": "string",
          "name": "Ava Chen",
          "properties": {
            "attack": 1,
            "defense": 1,
            "effect": "string",
            "type": "string"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].category` | string |  |
| `data[].common_locations` | array<string> |  |
| `data[].cooking_effect` | string |  |
| `data[].description` | string |  |
| `data[].dlc` | boolean |  |
| `data[].drops` | array<string> |  |
| `data[].edible` | boolean |  |
| `data[].fuse_attack_power` | number |  |
| `data[].hearts_recovered` | number |  |
| `data[].id` | number |  |
| `data[].image` | string |  |
| `data[].name` | string |  |
| `data[].properties` | object |  |
| `data[].properties.attack` | number |  |
| `data[].properties.defense` | number |  |
| `data[].properties.effect` | string |  |
| `data[].properties.type` | string |  |

## Native endpoint

Through the native Hyrule Compendium API, this operation is `GET /compendium/category/:category` (base URL `https://api.hyrule-compendium.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entries-by-category.md) for the provider-specific parameters and requirements.

