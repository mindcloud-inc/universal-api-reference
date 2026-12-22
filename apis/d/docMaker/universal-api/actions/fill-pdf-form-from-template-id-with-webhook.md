# DocMaker: Fill PDF Form From Template ID With Webhook

Creates a filled PDF form from a template ID with webhook in DocMaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/fill-pdf-form-from-template-id-with-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocMaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/fill-pdf-form-from-template-id-with-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "templateId": "s-w9-templ",
    "webhookUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/fill-pdf-form-from-template-id-with-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "templateId": "s-w9-templ",
      "webhookUrl": "https://example.com"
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
| `templateId` | string | yes | Example: `s-w9-templ`. |
| `data` | object | no |  |
| `webhookUrl` | string | yes |  |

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

Through the native DocMaker API, this operation is `POST /fill_pdf` (base URL `https://api.v2.docmaker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fill-pdf-form-from-template-id-with-webhook.md) for the provider-specific parameters and requirements.

