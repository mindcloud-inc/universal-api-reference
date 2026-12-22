# PDF4me Image Universal API Examples

These examples use the MindCloud API key and PDF4me Image connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Image Metadata

Retrieves metadata for an image in PDF4me Image.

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

Example response:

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

See the full [Get Image Metadata action reference](actions/get-image-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pDF4meImage/latest/actions/get-image-metadata).
