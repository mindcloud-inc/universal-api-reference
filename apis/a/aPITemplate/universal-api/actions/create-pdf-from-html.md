# API Template: Create PDF From HTML

Creates a PDF from HTML in API Template.

```
POST https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/create-pdf-from-html/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a API Template `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/create-pdf-from-html/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/create-pdf-from-html/run', {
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
| `html` | string | no | HTML body content for the PDF. |
| `css` | string | no | CSS styles to apply to the PDF. |
| `data` | object | no | Data values for Jinja placeholders in the HTML body. |
| `settings` | object | no | Rendering settings for the generated PDF. |
| `exportType` | string | no | Return the output as JSON metadata or a file response. |
| `expiration` | number | no | Minutes before the generated file expires; use 0 to store permanently. |
| `outputFormat` | string | no | Output format for the generated PDF. |
| `filename` | string | no | Filename for the generated file. |
| `cloudStorage` | number | no | Whether to upload the generated file to APITemplate cloud storage. |
| `asyncMode` | string | no | Generate the file asynchronously. |
| `webhookUrl` | string | no | Webhook URL for async completion notifications. |
| `webhookMethod` | string | no | HTTP method for the webhook callback. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native API Template API returns.

## Native endpoint

Through the native API Template API, this operation is `POST /v2/create-pdf-from-html` (base URL `https://rest.apitemplate.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-pdf-from-html.md) for the provider-specific parameters and requirements.

