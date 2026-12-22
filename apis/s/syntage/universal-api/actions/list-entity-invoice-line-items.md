# Syntage: List Entity Invoice Line Items

Retrieves invoice line items for an entity in Syntage.

```
POST https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-invoice-line-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syntage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-invoice-line-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-invoice-line-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@id": "string",
      "@type": "string",
      "description": "string",
      "discountAmount": 1,
      "id": "string",
      "identificationNumber": "string",
      "invoice": {},
      "productIdentification": "string",
      "quantity": 1,
      "retainedTaxes": {},
      "totalAmount": 1,
      "transferredTaxes": {},
      "unitAmount": 1,
      "unitCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@id` | string |  |
| `@type` | string |  |
| `description` | string |  |
| `discountAmount` | number |  |
| `id` | string |  |
| `identificationNumber` | string |  |
| `invoice` | object |  |
| `productIdentification` | string |  |
| `quantity` | number |  |
| `retainedTaxes` | object |  |
| `totalAmount` | number |  |
| `transferredTaxes` | object |  |
| `unitAmount` | number |  |
| `unitCode` | string |  |

## Native endpoint

Through the native Syntage API, this operation is `GET /entities/:entityId/invoices/line-items` (base URL `https://api.sandbox.syntage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-invoice-line-items.md) for the provider-specific parameters and requirements.

