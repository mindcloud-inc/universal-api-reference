# WeSupply: Get Shipping Estimates For Multiple Products

Retrieves shipping estimates from WeSupply for multiple products.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-shipping-estimates-for-multiple-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-shipping-estimates-for-multiple-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/get-shipping-estimates-for-multiple-products/run', {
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
| `locationType` | string | no | The lookup mode for the shipping estimate, such as zip code. |
| `requestId` | string | no | A caller-provided identifier for the shipping estimate request. |
| `zipCode` | string | no | The destination postal code for the shipping estimate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AllowedCountries": [
        "string"
      ],
      "Estimates": "string",
      "LocationID": "string",
      "LocationType": "string",
      "RequestID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AllowedCountries[]` | string |  |
| `Estimates` | string |  |
| `LocationID` | string |  |
| `LocationType` | string |  |
| `RequestID` | string |  |

## Native endpoint

Through the native WeSupply API, this operation is `POST /shippingEstimates` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipping-estimates-for-multiple-products.md) for the provider-specific parameters and requirements.

