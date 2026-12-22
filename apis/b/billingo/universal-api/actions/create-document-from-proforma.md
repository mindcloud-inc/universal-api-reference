# Billingo: Create Document From Proforma

Creates a document from a proforma in Billingo.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/create-document-from-proforma/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/create-document-from-proforma/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/create-document-from-proforma/run', {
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
| `id` | number | yes | Billingo proforma document ID. Default: `0`. |
| `fulfillmentDate` | date | no | Optional fulfillment date for the new document. |
| `dueDate` | date | no | Optional due date for the new document. |
| `comment` | string | no | Optional comment for the new document. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "gross_total": 1,
      "id": 1,
      "invoice_number": "string",
      "payment_status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Document currency. |
| `gross_total` | number | Gross total. |
| `id` | number | Created document ID. |
| `invoice_number` | string | Document invoice number. |
| `payment_status` | string | Document payment status. |
| `type` | string | Document type. |

## Native endpoint

Through the native Billingo API, this operation is `POST /documents/:id/create-from-proforma` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-document-from-proforma.md) for the provider-specific parameters and requirements.

