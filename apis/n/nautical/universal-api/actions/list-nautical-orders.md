# Nautical: List Nautical Orders

Retrieves a list of Nautical orders.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-nautical-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-nautical-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-nautical-orders/run', {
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
        "nauticalOrders": {
          "edges": [
            {
              "node": {
                "created": "string",
                "id": "string",
                "status": "string",
                "updated": "string"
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
| `data.nauticalOrders.edges[].node.created` | string |  |
| `data.nauticalOrders.edges[].node.id` | string |  |
| `data.nauticalOrders.edges[].node.status` | string |  |
| `data.nauticalOrders.edges[].node.updated` | string |  |
| `data.nauticalOrders.pageInfo.endCursor` | string |  |
| `data.nauticalOrders.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-nautical-orders.md) for the provider-specific parameters and requirements.

