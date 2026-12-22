# TravelPerk: Get Invoice

Retrieves an invoice from TravelPerk.

```
POST https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TravelPerk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceSerialNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/travelPerk/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceSerialNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceSerialNumber` | string | yes | The invoice serial number to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billing_information": {},
      "billing_period": "string",
      "currency": "string",
      "due_date": "string",
      "from_date": "string",
      "issuing_date": "string",
      "lines": {},
      "mode": "string",
      "pdf": "string",
      "profile_id": "string",
      "profile_name": "Ava Chen",
      "reference": "string",
      "serial_number": "string",
      "status": "string",
      "taxes_summary": [
        {}
      ],
      "to_date": "string",
      "total": "string",
      "travelperk_bank_account": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing_information` | object |  |
| `billing_period` | string |  |
| `currency` | string |  |
| `due_date` | string |  |
| `from_date` | string |  |
| `issuing_date` | string |  |
| `lines` | object |  |
| `mode` | string |  |
| `pdf` | string |  |
| `profile_id` | string |  |
| `profile_name` | string |  |
| `reference` | string |  |
| `serial_number` | string |  |
| `status` | string |  |
| `taxes_summary` | array<object> |  |
| `to_date` | string |  |
| `total` | string |  |
| `travelperk_bank_account` | object |  |

## Native endpoint

Through the native TravelPerk API, this operation is `GET /invoices/:invoiceSerialNumber` (base URL `https://api.sandbox-travelperk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

