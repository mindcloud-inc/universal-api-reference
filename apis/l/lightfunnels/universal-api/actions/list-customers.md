# Lightfunnels: List Customers



```
POST https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/list-customers/run', {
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
      "customers": {
        "edges": [
          {
            "cursor": "string",
            "node": {
              "fullName": "Ava Chen",
              "id": "string",
              "ordersCount": 1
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
| `customers` | object | Customer connection. |
| `customers.edges` | array<object> | Customer edges. |
| `customers.edges[].cursor` | string | Pagination cursor. |
| `customers.edges[].node` | object | Customer node. |
| `customers.edges[].node.fullName` | string | Customer full name. |
| `customers.edges[].node.id` | string | Customer id. |
| `customers.edges[].node.ordersCount` | number | Customer order count. |
| `customers.pageInfo` | object | Pagination info. |
| `customers.pageInfo.endCursor` | string | Last cursor. |
| `customers.pageInfo.hasNextPage` | boolean | Whether more customers exist. |

## Native endpoint

Through the native Lightfunnels API, this operation is `POST /api/v2` (base URL `https://services.lightfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

