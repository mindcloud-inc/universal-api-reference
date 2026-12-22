# Invoice.xhub: Generate Switzerland QR-Bill Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/generate-switzerland-qr-bill-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invoice.xhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/generate-switzerland-qr-bill-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoice": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/generate-switzerland-qr-bill-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoice": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoice` | object | yes | Invoice payload to generate the document from. |
| `formatOptions` | object | no | Optional format-specific generation options. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "errors": [
        {}
      ],
      "filename": "Ava Chen",
      "format": "string",
      "hash": "string",
      "mimeType": "string",
      "success": true,
      "warnings": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |
| `errors` | array<object> |  |
| `filename` | string |  |
| `format` | string |  |
| `hash` | string |  |
| `mimeType` | string |  |
| `success` | boolean |  |
| `warnings` | array<object> |  |

## Native endpoint

Through the native Invoice.xhub API, this operation is `POST /api/v1/invoice/CH/QR-BILL/generate` (base URL `https://service.invoice-api.xhub.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-switzerland-qr-bill-invoice.md) for the provider-specific parameters and requirements.

