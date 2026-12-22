# Encodian - Image: Image - Extract Metadata

Retrieves image metadata from Encodian - Image.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-extract-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Image `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-extract-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianImage/actions/image-extract-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "string"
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
| `simplifiedLatLongFormat` | boolean | no | Return latitude and longitude as formatted strings when location metadata is available. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bitsPerPixel": 1,
      "Errors": [
        "string"
      ],
      "exifDataJson": "string",
      "fileSize": "string",
      "hasExifData": true,
      "hasXmpData": true,
      "height": 1,
      "horizontalResolution": 1,
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "imageFormat": "string",
      "OperationId": "string",
      "OperationStatus": "string",
      "orientation": "string",
      "verticalResolution": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bitsPerPixel` | number | Bits per pixel. |
| `Errors` | array<string> | Error messages, if any. |
| `exifDataJson` | string | EXIF data as a JSON string. |
| `fileSize` | string | Image file size in MB. |
| `hasExifData` | boolean | Whether EXIF data is present. |
| `hasXmpData` | boolean | Whether XMP data is present. |
| `height` | number | Image height in pixels. |
| `horizontalResolution` | number | Horizontal resolution in DPI. |
| `HttpStatusCode` | number | HTTP status code. |
| `HttpStatusMessage` | string | HTTP status message. |
| `imageFormat` | string | Image file format. |
| `OperationId` | string | Unique Encodian operation ID. |
| `OperationStatus` | string | Encodian operation status. |
| `orientation` | string | Image orientation. |
| `verticalResolution` | number | Vertical resolution in DPI. |
| `width` | number | Image width in pixels. |

## Native endpoint

Through the native Encodian - Image API, this operation is `POST /api/v1/Image/GetImageInfo` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/image-extract-metadata.md) for the provider-specific parameters and requirements.

