# Shopify: List Order Payment Transactions



```
POST https://connect.mindcloud.co/v2/universal/apps/shopify/actions/get-order-transactions-graph-ql/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopify/actions/get-order-transactions-graph-ql/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.orderId": "gid://shopify/Order/1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopify/actions/get-order-transactions-graph-ql/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.orderId": "gid://shopify/Order/1234567890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | Order selection inputs. |
| `variables.orderId` | string | yes | The Shopify GraphQL Order ID to retrieve payment transactions for. Example: `gid://shopify/Order/1234567890`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shopify API returns.

## Native endpoint

Through the native Shopify API, this operation is `POST 2026-07/graphql.json` (base URL `https://{{credentials.storeName}}.myshopify.com/admin/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-transactions-graph-ql.md) for the provider-specific parameters and requirements.

