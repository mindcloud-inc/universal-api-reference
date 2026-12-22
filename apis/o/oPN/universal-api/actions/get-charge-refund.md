# OPN: Get Charge Refund

Retrieves details for a charge refund from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-charge-refund/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-charge-refund/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "refundId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-charge-refund/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "refundId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The charge ID that owns the refund. |
| `refundId` | string | yes | The refund ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acquirer_reference_number": "string",
      "amount": 1,
      "approval_code": "string",
      "capture": "string",
      "charge": "string",
      "created_at": "string",
      "currency": "string",
      "funding_amount": 1,
      "funding_currency": "string",
      "id": "string",
      "livemode": true,
      "location": "string",
      "merchant_name": "Ava Chen",
      "merchant_uid": "string",
      "metadata": {},
      "object": "string",
      "status": "string",
      "terminal": "string",
      "voided": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acquirer_reference_number` | string |  |
| `amount` | number |  |
| `approval_code` | string |  |
| `capture` | string |  |
| `charge` | string |  |
| `created_at` | string |  |
| `currency` | string |  |
| `funding_amount` | number |  |
| `funding_currency` | string |  |
| `id` | string |  |
| `livemode` | boolean |  |
| `location` | string |  |
| `merchant_name` | string |  |
| `merchant_uid` | string |  |
| `metadata` | object |  |
| `object` | string |  |
| `status` | string |  |
| `terminal` | string |  |
| `voided` | boolean |  |

## Native endpoint

Through the native OPN API, this operation is `GET /charges/:id/refunds/:refundId` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-charge-refund.md) for the provider-specific parameters and requirements.

