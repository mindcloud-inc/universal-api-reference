# DocMaker: Create Webpage PDF With Webhook Object ID and Type

Creates a webpage PDF with webhook object details in DocMaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-webpage-pdf-with-webhook-object-id-and-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocMaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-webpage-pdf-with-webhook-object-id-and-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "url": "https://example.com",
    "pageSize": "string",
    "landscape": true,
    "webhookUrl": "https://example.com",
    "webhookObjectId": "string",
    "webhookObjectType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-webpage-pdf-with-webhook-object-id-and-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "url": "https://example.com",
      "pageSize": "string",
      "landscape": true,
      "webhookUrl": "https://example.com",
      "webhookObjectId": "string",
      "webhookObjectType": "string"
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
| `url` | string | yes |  |
| `pageSize` | string | yes |  |
| `landscape` | boolean | yes |  |
| `webhookUrl` | string | yes |  |
| `webhookObjectId` | string | yes |  |
| `webhookObjectType` | string | yes |  |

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
| `jobId` | string | The DocMaker job identifier. |
| `status` | string | The initial DocMaker job status. |

## Native endpoint

Through the native DocMaker API, this operation is `POST /page_pdf` (base URL `https://api.v2.docmaker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-webpage-pdf-with-webhook-object-id-and-type.md) for the provider-specific parameters and requirements.

