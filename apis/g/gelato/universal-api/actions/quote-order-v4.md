# Gelato: Quote Order v4

Retrieves shipping quotes for order items in Gelato v4.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/quote-order-v4/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/quote-order-v4/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderReferenceId": "string",
    "customerReferenceId": "string",
    "currency": "string",
    "recipient": {},
    "products[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/quote-order-v4/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderReferenceId": "string",
      "customerReferenceId": "string",
      "currency": "string",
      "recipient": {},
      "products[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderReferenceId` | string | yes |  |
| `customerReferenceId` | string | yes |  |
| `currency` | string | yes |  |
| `recipient` | object | yes |  |
| `products[]` | array<object> | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Gelato API returns.

## Native endpoint

Through the native Gelato API, this operation is `POST /v4/orders:quote` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/quote-order-v4.md) for the provider-specific parameters and requirements.

