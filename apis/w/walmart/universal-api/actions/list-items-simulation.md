# Walmart: List Items - Simulation

Retrieve all items from a partner’s catalog in the Dynamic Sandbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-items-simulation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-items-simulation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-items-simulation/run', {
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
      "gtin": "string",
      "lifecycleStatus": "string",
      "mart": "string",
      "price": {
        "amount": 1,
        "currency": "string"
      },
      "productName": "Ava Chen",
      "productType": "string",
      "publishedStatus": "string",
      "shelf": "string",
      "sku": "string",
      "upc": "string",
      "wpid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gtin` | string |  |
| `lifecycleStatus` | string |  |
| `mart` | string |  |
| `price.amount` | number |  |
| `price.currency` | string |  |
| `productName` | string |  |
| `productType` | string |  |
| `publishedStatus` | string |  |
| `shelf` | string |  |
| `sku` | string |  |
| `upc` | string |  |
| `wpid` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v1/simulations/items` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-items-simulation.md) for the provider-specific parameters and requirements.

