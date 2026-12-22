# Encodian - Image: Image - Convert Format

Creates an image in a new format in Encodian - Image.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-convert-format/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Image `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-convert-format/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "string",
    "newImageFormat": "BMP",
    "fileName": "Ava Chen",
    "currentImageFormat": "BMP"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-convert-format/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "string",
      "newImageFormat": "BMP",
      "fileName": "Ava Chen",
      "currentImageFormat": "BMP"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileContent` | string | yes | Base64 content of the source image file. |
| `newImageFormat` | list | yes | The target image file format. One of: `BMP`, `GIF`, `JPG`, `PNG`, `TIF`. |
| `fileName` | string | yes | The filename of the source image file. |
| `currentImageFormat` | list | yes | The current image file format. One of: `BMP`, `GIF`, `HEIC`, `JPG`, `PNG`, `TIF`. Default: `BMP`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Errors": [
        "string"
      ],
      "FileContent": "string",
      "Filename": "Ava Chen",
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "OperationId": "string",
      "OperationStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Errors` | array<string> | Error messages, if any. |
| `FileContent` | string | Base64 content of the processed image. |
| `Filename` | string | The filename of the processed image. |
| `HttpStatusCode` | number | HTTP status code. |
| `HttpStatusMessage` | string | HTTP status message. |
| `OperationId` | string | Unique Encodian operation ID. |
| `OperationStatus` | string | Encodian operation status. |

## Native endpoint

Through the native Encodian - Image API, this operation is `POST /api/v1/Image/ImageConvertFormat` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/image-convert-format.md) for the provider-specific parameters and requirements.

