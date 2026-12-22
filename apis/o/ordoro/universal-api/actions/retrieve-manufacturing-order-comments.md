# Ordoro: Retrieve Manufacturing Order Comments

Retrieves comments for an Ordoro manufacturing order.

```
POST https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/retrieve-manufacturing-order-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ordoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/retrieve-manufacturing-order-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/retrieve-manufacturing-order-comments/run', {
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
      "comment": [
        {}
      ],
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | array<object> |  |
| `count` | number |  |

## Native endpoint

Through the native Ordoro API, this operation is `GET /v3/manufacturing_order/{reference_id}/comment` (base URL `https://api.ordoro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-manufacturing-order-comments.md) for the provider-specific parameters and requirements.

