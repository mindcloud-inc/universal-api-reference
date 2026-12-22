# ChargeOver: Get Invoice

Retrieves detailed invoice records from ChargeOver.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeOver `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeOver/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | number | yes | The ChargeOver invoice ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "customer_id": 1,
      "date": "string",
      "due_date": "string",
      "invoice_id": 1,
      "invoice_status_name": "Ava Chen",
      "is_paid": true,
      "is_void": true,
      "package_id": 1,
      "payments": 1,
      "refnumber": 1,
      "total": 1,
      "url_pdflink": "https://example.com",
      "url_self": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `customer_id` | number |  |
| `date` | string |  |
| `due_date` | string |  |
| `invoice_id` | number |  |
| `invoice_status_name` | string |  |
| `is_paid` | boolean |  |
| `is_void` | boolean |  |
| `package_id` | number |  |
| `payments` | number |  |
| `refnumber` | number |  |
| `total` | number |  |
| `url_pdflink` | string |  |
| `url_self` | string |  |

## Native endpoint

Through the native ChargeOver API, this operation is `GET /invoice/:invoice_id` (base URL `https://{{credentials.siteName}}.chargeover.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

