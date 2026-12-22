# Creatomate: Create Render With Webhook Callback

Creates a render with a webhook callback in Creatomate.

```
POST https://connect.mindcloud.co/v2/universal/apps/creatomate/actions/create-render-with-webhook-callback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Creatomate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/creatomate/actions/create-render-with-webhook-callback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "0bb2ceb3-50b5-48f0-9fe2-84e6bcba43c0",
    "webhookUrl": "https://example.com/creatomate-webhook"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/creatomate/actions/create-render-with-webhook-callback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "0bb2ceb3-50b5-48f0-9fe2-84e6bcba43c0",
      "webhookUrl": "https://example.com/creatomate-webhook"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | The ID of the template to render. Example: `0bb2ceb3-50b5-48f0-9fe2-84e6bcba43c0`. |
| `webhookUrl` | string | yes | The URL to call when the render completes. Example: `https://example.com/creatomate-webhook`. |
| `modifications` | object | no | A key-value object of template modifications. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": 1,
      "error_message": "string",
      "file_size": 1,
      "frame_rate": 1,
      "height": 1,
      "id": "string",
      "metadata": "string",
      "modifications": {},
      "output_format": "string",
      "render_scale": 1,
      "snapshot_url": "https://example.com",
      "status": "string",
      "template_id": "string",
      "template_name": "Ava Chen",
      "template_tags": [
        "string"
      ],
      "url": "https://example.com",
      "webhook_url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | number |  |
| `error_message` | string |  |
| `file_size` | number |  |
| `frame_rate` | number |  |
| `height` | number |  |
| `id` | string |  |
| `metadata` | string |  |
| `modifications` | object |  |
| `output_format` | string |  |
| `render_scale` | number |  |
| `snapshot_url` | string |  |
| `status` | string |  |
| `template_id` | string |  |
| `template_name` | string |  |
| `template_tags` | array<string> |  |
| `url` | string |  |
| `webhook_url` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Creatomate API, this operation is `POST /v2/renders` (base URL `https://api.creatomate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-render-with-webhook-callback.md) for the provider-specific parameters and requirements.

