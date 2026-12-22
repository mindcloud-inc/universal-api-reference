# Shopper Approved: Get Product Aggregate Statistics

Retrieves product aggregate statistics from Shopper Approved.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-product-aggregate-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopper Approved `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-product-aggregate-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-product-aggregate-statistics/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `byMatchKey` | boolean | no | Whether to group product aggregates by a matching key like SKU or MPN. |
| `siteOnly` | boolean | no | Whether to return only the site_totals object. |
| `fastMode` | boolean | no | Whether to use the optimized fastmode query. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "productTotals": {},
      "siteTotals": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `productTotals` | object |  |
| `siteTotals` | object |  |

## Native endpoint

Through the native Shopper Approved API, this operation is `GET /aggregates/products/:siteid` (base URL `https://api.shopperapproved.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-aggregate-statistics.md) for the provider-specific parameters and requirements.

