# PostGrid Print & Mail: Cancel Cheque

Cancels a cheque in PostGrid Print & Mail.

```
POST https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/cancel-cheque/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostGrid Print & Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/cancel-cheque/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/cancel-cheque/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "bankAccount": "string",
      "cancellation": {},
      "carrierTracking": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currencyCode": "string",
      "description": "string",
      "envelope": "string",
      "from": {},
      "id": "string",
      "live": true,
      "mailingClass": "string",
      "number": 1,
      "object": "string",
      "pageCount": 1,
      "sendDate": "2026-05-07T12:00:00.000Z",
      "size": "string",
      "status": "string",
      "to": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `bankAccount` | string |  |
| `cancellation` | object |  |
| `carrierTracking` | object |  |
| `createdAt` | date |  |
| `currencyCode` | string |  |
| `description` | string |  |
| `envelope` | string |  |
| `from` | object |  |
| `id` | string |  |
| `live` | boolean |  |
| `mailingClass` | string |  |
| `number` | number |  |
| `object` | string |  |
| `pageCount` | number |  |
| `sendDate` | date |  |
| `size` | string |  |
| `status` | string |  |
| `to` | object |  |
| `updatedAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native PostGrid Print & Mail API, this operation is `DELETE /cheques/{{id}}` (base URL `https://api.postgrid.com/print-mail/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-cheque.md) for the provider-specific parameters and requirements.

