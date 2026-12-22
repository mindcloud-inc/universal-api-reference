# OpenRegister: Get Realtime Document

Retrieves a realtime company document from OpenRegister.

```
POST https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-realtime-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenRegister `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-realtime-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "DE-HRB-D2601-145602",
    "documentCategory": "current_printout"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-realtime-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "DE-HRB-D2601-145602",
      "documentCategory": "current_printout"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | Company ID to retrieve a realtime document for. Example: `DE-HRB-D2601-145602`. |
| `documentCategory` | string | yes | Document category to retrieve. Default: `current_printout`. Example: `current_printout`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "file_date": "2026-05-07T12:00:00.000Z",
      "file_name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Document category. |
| `file_date` | date | Document file date. |
| `file_name` | string | Document file name. |
| `url` | string | Download URL for the realtime document. |

## Native endpoint

Through the native OpenRegister API, this operation is `GET /v1/document` (base URL `https://api.openregister.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-realtime-document.md) for the provider-specific parameters and requirements.

