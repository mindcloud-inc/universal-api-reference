# PostGrid Print & Mail: List Letters

Retrieves letters from PostGrid Print & Mail.

```
POST https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/list-letters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostGrid Print & Mail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/list-letters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/list-letters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Filter results by a free-text search string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressPlacement": "string",
      "attachedPDF": {},
      "cancellation": {},
      "carrierTracking": {},
      "color": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "doubleSided": true,
      "envelope": "string",
      "envelopeType": "string",
      "from": {},
      "html": "string",
      "id": "string",
      "live": true,
      "mailingClass": "string",
      "object": "string",
      "pageCount": 1,
      "sendDate": "2026-05-07T12:00:00.000Z",
      "size": "string",
      "status": "string",
      "template": "string",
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
| `addressPlacement` | string |  |
| `attachedPDF` | object |  |
| `cancellation` | object |  |
| `carrierTracking` | object |  |
| `color` | boolean |  |
| `createdAt` | date |  |
| `description` | string |  |
| `doubleSided` | boolean |  |
| `envelope` | string |  |
| `envelopeType` | string |  |
| `from` | object |  |
| `html` | string |  |
| `id` | string |  |
| `live` | boolean |  |
| `mailingClass` | string |  |
| `object` | string |  |
| `pageCount` | number |  |
| `sendDate` | date |  |
| `size` | string |  |
| `status` | string |  |
| `template` | string |  |
| `to` | object |  |
| `updatedAt` | date |  |
| `url` | string |  |

## Native endpoint

Through the native PostGrid Print & Mail API, this operation is `GET /letters` (base URL `https://api.postgrid.com/print-mail/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-letters.md) for the provider-specific parameters and requirements.

