# Gumroad: Get Offer Code

Retrieves an offer code from Gumroad.

```
POST https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/get-offer-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gumroad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/get-offer-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gumroad/actions/get-offer-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | The product ID. |
| `id` | string | yes | The offer code ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "offerCode": {
        "amountCents": 1,
        "id": "string",
        "maxPurchaseCount": 1,
        "name": "Ava Chen",
        "timesUsed": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `offerCode` | object |  |
| `offerCode.amountCents` | number |  |
| `offerCode.id` | string |  |
| `offerCode.maxPurchaseCount` | number |  |
| `offerCode.name` | string |  |
| `offerCode.timesUsed` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Gumroad API, this operation is `GET /products/:product_id/offer_codes/:id` (base URL `https://api.gumroad.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-offer-code.md) for the provider-specific parameters and requirements.

