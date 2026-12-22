# Lightfunnels: List Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-orders/run', {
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
      "orders": {
        "edges": [
          {
            "cursor": "string",
            "node": {
              "createdAt": "string",
              "id": "string",
              "name": "Ava Chen",
              "total": 1
            }
          }
        ],
        "pageInfo": {
          "endCursor": "string",
          "hasNextPage": true
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orders` | object | Order connection. |
| `orders.edges` | array<object> | Order edges. |
| `orders.edges[].cursor` | string | Pagination cursor. |
| `orders.edges[].node` | object | Order node. |
| `orders.edges[].node.createdAt` | string | Order creation timestamp. |
| `orders.edges[].node.id` | string | Order id. |
| `orders.edges[].node.name` | string | Order name. |
| `orders.edges[].node.total` | number | Order total. |
| `orders.pageInfo` | object | Pagination info. |
| `orders.pageInfo.endCursor` | string | Last cursor. |
| `orders.pageInfo.hasNextPage` | boolean | Whether more orders exist. |

## Native endpoint

Through the native Lightfunnels API, this operation is `POST /api/v2` (base URL `https://services.lightfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

