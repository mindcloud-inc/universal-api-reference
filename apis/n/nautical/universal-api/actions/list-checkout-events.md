# Nautical: List Checkout Events

Retrieves a list of checkout events from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-checkout-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-checkout-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-checkout-events/run', {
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
        "checkoutEvents": {
          "edges": [
            {
              "node": {
                "checkoutId": "string",
                "createdAt": "string",
                "id": "string",
                "type": "string"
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
| `data.checkoutEvents.edges[].node.checkoutId` | string |  |
| `data.checkoutEvents.edges[].node.createdAt` | string |  |
| `data.checkoutEvents.edges[].node.id` | string |  |
| `data.checkoutEvents.edges[].node.type` | string |  |
| `data.checkoutEvents.pageInfo.endCursor` | string |  |
| `data.checkoutEvents.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-checkout-events.md) for the provider-specific parameters and requirements.

