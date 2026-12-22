# Uwear.ai: Get All Clothing Items

Retrieves clothing items from Uwear.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-all-clothing-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uwear.ai `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-all-clothing-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-all-clothing-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "current_page": 1,
      "data": [
        {}
      ],
      "max_page": 1,
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current_page` | number |  |
| `data` | array<object> |  |
| `max_page` | number |  |
| `total_count` | number |  |

## Native endpoint

Through the native Uwear.ai API, this operation is `GET /api/v1/clothing-items` (base URL `https://api.uwear.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-clothing-items.md) for the provider-specific parameters and requirements.

