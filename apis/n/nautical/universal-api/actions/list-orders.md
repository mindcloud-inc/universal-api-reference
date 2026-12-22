# Nautical: List Orders

Retrieves a list of orders from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-orders/run', {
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
      "data": {
        "orders": {
          "edges": [
            {
              "node": {
                "created": "string",
                "id": "string",
                "number": "string",
                "status": "string"
              }
            }
          ],
          "pageInfo": {
            "endCursor": "string",
            "hasNextPage": true
          }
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
| `data.orders.edges[].node.created` | string | Order created timestamp. |
| `data.orders.edges[].node.id` | string | Order id. |
| `data.orders.edges[].node.number` | string | Order number. |
| `data.orders.edges[].node.status` | string | Order status. |
| `data.orders.pageInfo.endCursor` | string | Cursor for the next page. |
| `data.orders.pageInfo.hasNextPage` | boolean | Whether another page exists. |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

