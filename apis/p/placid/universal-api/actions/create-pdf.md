# Placid: Create PDF

Creates a new PDF in Placid from template pages.

```
POST https://connect.mindcloud.co/v2/universal/apps/placid/actions/create-pdf/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Placid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placid/actions/create-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placid/actions/create-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webhookSuccess` | string | no |  |
| `passthrough` | string | no |  |
| `pages[]` | array<object> | no |  |
| `pages[].templateUuid` | string | no |  |
| `pages[].layers` | object | no |  |
| `transfer` | object | no |  |
| `modifications` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "passthrough": "string",
      "pdfUrl": "https://example.com",
      "pollingUrl": "https://example.com",
      "status": "string",
      "transferUrl": "https://example.com",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `passthrough` | string |  |
| `pdfUrl` | string |  |
| `pollingUrl` | string |  |
| `status` | string |  |
| `transferUrl` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Placid API, this operation is `POST /api/rest/pdfs` (base URL `https://api.placid.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pdf.md) for the provider-specific parameters and requirements.

