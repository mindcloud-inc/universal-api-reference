# Syntage: List Entity Invoices

Retrieves invoices for an entity in Syntage.

```
POST https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syntage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-invoices/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syntage/actions/list-entity-invoices/run', {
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
| `entityId` | string | yes | The Syntage entity identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@id": "string",
      "@type": "string",
      "canceledAt": "2026-05-07T12:00:00.000Z",
      "cancellationProcessStatus": "string",
      "cancellationStatus": "string",
      "certifiedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "string",
      "creditedAmount": 1,
      "currency": "string",
      "discount": 1,
      "dueAmount": 1,
      "exchangeRate": 1,
      "fullyPaidAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "internalIdentifier": "string",
      "isIssuer": true,
      "isReceiver": true,
      "issuedAt": "2026-05-07T12:00:00.000Z",
      "issuer": {},
      "lastPaymentDate": "2026-05-07T12:00:00.000Z",
      "pac": "string",
      "paidAmount": 1,
      "paymentMethod": "string",
      "paymentTerms": "string",
      "paymentTermsRaw": "string",
      "paymentType": "string",
      "pdf": true,
      "placeOfIssue": "string",
      "receiver": {},
      "reference": "string",
      "relations": [
        {}
      ],
      "status": "string",
      "subtotal": 1,
      "subtotalCreditedAmount": 1,
      "tags": [
        {}
      ],
      "tax": 1,
      "total": 1,
      "type": "string",
      "updatedAt": "string",
      "usage": "string",
      "uuid": "string",
      "version": 1,
      "xml": true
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
| `canceledAt` | date |  |
| `cancellationProcessStatus` | string |  |
| `cancellationStatus` | string |  |
| `certifiedAt` | date |  |
| `createdAt` | string |  |
| `creditedAmount` | number |  |
| `currency` | string |  |
| `discount` | number |  |
| `dueAmount` | number |  |
| `exchangeRate` | number |  |
| `fullyPaidAt` | date |  |
| `id` | string |  |
| `internalIdentifier` | string |  |
| `isIssuer` | boolean |  |
| `isReceiver` | boolean |  |
| `issuedAt` | date |  |
| `issuer` | object |  |
| `lastPaymentDate` | date |  |
| `pac` | string |  |
| `paidAmount` | number |  |
| `paymentMethod` | string |  |
| `paymentTerms` | string |  |
| `paymentTermsRaw` | string |  |
| `paymentType` | string |  |
| `pdf` | boolean |  |
| `placeOfIssue` | string |  |
| `receiver` | object |  |
| `reference` | string |  |
| `relations` | array<object> |  |
| `status` | string |  |
| `subtotal` | number |  |
| `subtotalCreditedAmount` | number |  |
| `tags` | array<object> |  |
| `tax` | number |  |
| `total` | number |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `usage` | string |  |
| `uuid` | string |  |
| `version` | number |  |
| `xml` | boolean |  |

## Native endpoint

Through the native Syntage API, this operation is `GET /entities/:entityId/invoices` (base URL `https://api.sandbox.syntage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-invoices.md) for the provider-specific parameters and requirements.

