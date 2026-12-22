# Refrens: Get Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/refrens/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Refrens `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refrens/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/refrens/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | string | yes | Refrens invoice ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "billedBy": {},
      "billedTo": {},
      "billType": "string",
      "client": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "finalTotal": {},
      "invoiceDate": "2026-05-07T12:00:00.000Z",
      "invoiceNumber": "string",
      "invoiceTitle": "string",
      "items": [
        {}
      ],
      "share": {},
      "status": "string",
      "tags": [
        "string"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `billedBy` | object |  |
| `billedTo` | object |  |
| `billType` | string |  |
| `client` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `finalTotal` | object |  |
| `invoiceDate` | date |  |
| `invoiceNumber` | string |  |
| `invoiceTitle` | string |  |
| `items` | array<object> |  |
| `share` | object |  |
| `status` | string |  |
| `tags` | array<string> |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Refrens API, this operation is `GET /businesses/:urlKey/invoices/:invoiceId` (base URL `https://api.refrens.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

