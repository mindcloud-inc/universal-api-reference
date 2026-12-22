# Picnie: Create Image

Creates an image in Picnie from a template.

```
POST https://connect.mindcloud.co/v2/universal/apps/picnie/actions/create-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picnie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/picnie/actions/create-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "templateId": "2075",
    "templateName": "Simple Happy Thanksgiving",
    "details": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/picnie/actions/create-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "templateId": "2075",
      "templateName": "Simple Happy Thanksgiving",
      "details": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project ID that will own the generated image. |
| `templateId` | number | yes | Template ID to use for image generation. Example: `2075`. |
| `templateName` | string | yes | Template name expected by Picnie. Example: `Simple Happy Thanksgiving`. |
| `outputImageQuality` | string | no | Optional image quality: Maximum, High, Medium, or Low. Example: `High`. |
| `outputImageFormat` | string | no | Optional output format: jpg, png, gif, or webp. Example: `png`. |
| `details` | object<object> | yes | Template field values to merge into the generated image. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "message": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | boolean |  |
| `message` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Picnie API, this operation is `POST /create-image` (base URL `https://picnie.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-image.md) for the provider-specific parameters and requirements.

