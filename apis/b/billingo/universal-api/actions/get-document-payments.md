# Billingo: Get Document Payments

Retrieves payment history for a document in Billingo.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-document-payments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-document-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-document-payments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Billingo document ID from the path. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversion_rate": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "payment_method": "string",
      "price": 1,
      "voucher_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversion_rate` | number |  |
| `date` | date |  |
| `payment_method` | string |  |
| `price` | number |  |
| `voucher_number` | string |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /documents/:id/payments` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-payments.md) for the provider-specific parameters and requirements.

