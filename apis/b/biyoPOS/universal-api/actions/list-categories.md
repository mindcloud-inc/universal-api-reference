# Biyo POS: List Categories

Retrieves category records from Biyo POS.

```
POST https://connect.mindcloud.co/v2/universal/apps/biyoPOS/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Biyo POS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biyoPOS/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/biyoPOS/actions/list-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "archived": true,
      "color": 1,
      "description": "string",
      "id": 1,
      "image": "string",
      "name": "Ava Chen",
      "parent": {},
      "sorting": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `archived` | boolean |  |
| `color` | number |  |
| `description` | string |  |
| `id` | number |  |
| `image` | string |  |
| `name` | string |  |
| `parent` | object |  |
| `sorting` | number |  |

## Native endpoint

Through the native Biyo POS API, this operation is `GET /api/v1/categories/` (base URL `https://mindcloud.biyo.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

