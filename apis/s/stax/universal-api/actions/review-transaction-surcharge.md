# Stax: Review Transaction Surcharge

Calculates surcharge details for a transaction in Stax.

```
POST https://connect.mindcloud.co/v2/universal/apps/stax/actions/review-transaction-surcharge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/review-transaction-surcharge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stax/actions/review-transaction-surcharge/run', {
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
| `paymentMethodId` | string | no | Payment method identifier |
| `total` | string | no | Transaction total for surcharge review |

## Response

```json
{
  "success": true,
  "data": [
    {
      "binType": "string",
      "surchargeAmount": 1,
      "surchargeRate": 1,
      "totalWithSurchargeAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `binType` | string | Detected card BIN type. |
| `surchargeAmount` | number | Calculated surcharge amount. |
| `surchargeRate` | number | Applicable surcharge rate. |
| `totalWithSurchargeAmount` | number | Total amount including surcharge. |

## Native endpoint

Through the native Stax API, this operation is `GET /surcharge/review` (base URL `https://apiprod.fattlabs.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/review-transaction-surcharge.md) for the provider-specific parameters and requirements.

