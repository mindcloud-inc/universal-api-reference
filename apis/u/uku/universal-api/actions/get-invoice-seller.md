# Uku: Get Invoice Seller

Retrieves an invoice seller from Uku.

```
POST https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-invoice-seller/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uku `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-invoice-seller/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceSellerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-invoice-seller/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceSellerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceSellerId` | string | yes | Uku invoice seller ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "bank_1": "string",
      "bank_2": "string",
      "company_id": 1,
      "company_number": "string",
      "created_at": "string",
      "iban_1": "string",
      "iban_2": "string",
      "id": 1,
      "logo_url": "https://example.com",
      "name": "Ava Chen",
      "status": "string",
      "updated_at": "string",
      "vat_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `bank_1` | string |  |
| `bank_2` | string |  |
| `company_id` | number |  |
| `company_number` | string |  |
| `created_at` | string |  |
| `iban_1` | string |  |
| `iban_2` | string |  |
| `id` | number |  |
| `logo_url` | string |  |
| `name` | string |  |
| `status` | string |  |
| `updated_at` | string |  |
| `vat_number` | string |  |

## Native endpoint

Through the native Uku API, this operation is `GET /invoice_sellers/:invoiceSellerId` (base URL `https://app.getuku.com/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice-seller.md) for the provider-specific parameters and requirements.

