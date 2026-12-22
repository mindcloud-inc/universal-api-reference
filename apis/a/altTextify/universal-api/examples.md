# AltTextify Universal API Examples

These examples use the MindCloud API key and AltTextify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Images

Retrieves all account images from AltTextify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/list-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/list-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "alt_text": [
        "string"
      ],
      "asset_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "image_source": "string",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Images action reference](actions/list-images.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/altTextify/latest/actions/list-images).

## Upload Image From URL

Creates a new image in AltTextify from an image URL.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/upload-image-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "string",
    "lang": "en",
    "maxChars": "120"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/altTextify/actions/upload-image-from-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "string",
      "lang": "en",
      "maxChars": "120"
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
      "alt_text": "string",
      "asset_id": "string",
      "async": true,
      "created_at": "2026-05-07T12:00:00.000Z",
      "links": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Upload Image From URL action reference](actions/upload-image-from-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/altTextify/latest/actions/upload-image-from-url).
