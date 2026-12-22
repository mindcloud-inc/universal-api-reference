# Pipedrive: Add Product to Deal

Adds a product to a deal in Pipedrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/add-product-to-deal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/add-product-to-deal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dealId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/add-product-to-deal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dealId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dealId` | string | yes |  |
| `productId` | number | no |  |
| `itemPrice` | number | no |  |
| `quantity` | number | no |  |
| `comments` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pipedrive API returns.

## Native endpoint

Through the native Pipedrive API, this operation is `POST v2/deals/:dealId/products` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-product-to-deal.md) for the provider-specific parameters and requirements.

