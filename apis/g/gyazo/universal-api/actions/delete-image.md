# Gyazo: Delete Image

Deletes an existing image from Gyazo.

```
POST https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/delete-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gyazo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/delete-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageId": "8980c52421e452ac3355ca3e5cfe7a0c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/delete-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageId": "8980c52421e452ac3355ca3e5cfe7a0c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageId` | string | yes | The Gyazo image ID to delete. Example: `8980c52421e452ac3355ca3e5cfe7a0c`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "image_id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `image_id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Gyazo API, this operation is `DELETE /api/images/:image_id` (base URL `https://api.gyazo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-image.md) for the provider-specific parameters and requirements.

