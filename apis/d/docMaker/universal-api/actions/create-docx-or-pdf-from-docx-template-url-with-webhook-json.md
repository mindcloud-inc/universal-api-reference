# DocMaker: Create DOCX Or PDF from DOCX Template URL With Webhook JSON

Creates a DOCX or PDF from a template URL with webhook JSON in DocMaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-docx-or-pdf-from-docx-template-url-with-webhook-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocMaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-docx-or-pdf-from-docx-template-url-with-webhook-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "templateUrl": "https://example.com",
    "outputType": "string",
    "emptyTags": "string",
    "webhookUrl": "https://example.com",
    "webhookJson": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-docx-or-pdf-from-docx-template-url-with-webhook-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "templateUrl": "https://example.com",
      "outputType": "string",
      "emptyTags": "string",
      "webhookUrl": "https://example.com",
      "webhookJson": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `templateUrl` | string | yes |  |
| `data` | object | no |  |
| `outputType` | string | yes |  |
| `emptyTags` | string | yes |  |
| `webhookUrl` | string | yes |  |
| `webhookJson` | object | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native DocMaker API, this operation is `POST /docx_fill_convert` (base URL `https://api.v2.docmaker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-docx-or-pdf-from-docx-template-url-with-webhook-json.md) for the provider-specific parameters and requirements.

