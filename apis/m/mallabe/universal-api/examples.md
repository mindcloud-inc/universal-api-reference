# Mallabe Universal API Examples

These examples use the MindCloud API key and Mallabe connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Image Metadata

Retrieves metadata for an image from Mallabe.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-image-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-image-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "channels": 1,
      "density": 1,
      "depth": "string",
      "format": "string",
      "hasAlpha": true,
      "hasProfile": true,
      "height": 1,
      "isProgressive": true,
      "width": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Image Metadata action reference](actions/get-image-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mallabe/latest/actions/get-image-metadata).

## Compress Image

Creates a compressed image in Mallabe.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/compress-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "quality": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/compress-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "quality": 1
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
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Compress Image action reference](actions/compress-image.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mallabe/latest/actions/compress-image).
