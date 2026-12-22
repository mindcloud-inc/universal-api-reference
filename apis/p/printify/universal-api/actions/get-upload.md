# Printify: Get Upload

Retrieves an upload from Printify.

```
POST https://connect.mindcloud.co/v2/universal/apps/printify/actions/get-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Printify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/get-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image_id": "69d963664abf53269b1252a5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printify/actions/get-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image_id": "69d963664abf53269b1252a5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image_id` | string | yes | Printify upload image id. Default: `69d963664abf53269b1252a5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fileName": "Ava Chen",
      "height": 1,
      "id": "string",
      "mimeType": "string",
      "previewUrl": "https://example.com",
      "uploadTime": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fileName` | string |  |
| `height` | number |  |
| `id` | string |  |
| `mimeType` | string |  |
| `previewUrl` | string |  |
| `uploadTime` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Printify API, this operation is `GET /uploads/:image_id.json` (base URL `https://api.printify.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upload.md) for the provider-specific parameters and requirements.

