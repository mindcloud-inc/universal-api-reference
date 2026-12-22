# Nautical: List Marketplace Subscriptions

Retrieves a list of marketplace subscriptions from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-marketplace-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-marketplace-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-marketplace-subscriptions/run', {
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
        "marketplaceSubscriptions": {
          "edges": [
            {
              "node": {
                "id": "string",
                "isActive": true,
                "provider": "string",
                "providerCustomerId": "string"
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
| `data.marketplaceSubscriptions.edges[].node.id` | string |  |
| `data.marketplaceSubscriptions.edges[].node.isActive` | boolean |  |
| `data.marketplaceSubscriptions.edges[].node.provider` | string |  |
| `data.marketplaceSubscriptions.edges[].node.providerCustomerId` | string |  |
| `data.marketplaceSubscriptions.pageInfo.endCursor` | string |  |
| `data.marketplaceSubscriptions.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-marketplace-subscriptions.md) for the provider-specific parameters and requirements.

