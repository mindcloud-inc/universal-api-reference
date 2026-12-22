# PDF4me Image: Get Image Metadata

Retrieves metadata for an image in PDF4me Image.

```
POST https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/get-image-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PDF4me Image `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/get-image-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docContent": "string",
    "docName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDF4meImage/actions/get-image-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docContent": "string",
      "docName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docContent` | string | yes | Base64-encoded PNG or JPG image content. |
| `docName` | string | yes | File name for the uploaded image, including the extension. |
| `imageType` | string | no | Optional image type such as PNG or JPG when the provider needs it. Example: `PNG or JPG`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bitsperPixel": 1,
      "fileSize": 1,
      "hasExifData": true,
      "hasXmpData": true,
      "height": 1,
      "horizontalResolution": 1,
      "imageFormat": "string",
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
| `bitsperPixel` | number | Bits per pixel. |
| `fileSize` | number | Image size in bytes. |
| `hasExifData` | boolean | Whether EXIF data is present. |
| `hasXmpData` | boolean | Whether XMP data is present. |
| `height` | number | Image height in pixels. |
| `horizontalResolution` | number | Horizontal resolution. |
| `imageFormat` | string | Detected image format. |
| `verticalResolution` | number | Vertical resolution. |
| `width` | number | Image width in pixels. |

## Native endpoint

Through the native PDF4me Image API, this operation is `POST /GetImageMetadata` (base URL `https://api.pdf4me.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image-metadata.md) for the provider-specific parameters and requirements.

