# Sellfy Universal API Examples

These examples use the MindCloud API key and Sellfy connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get oEmbed

Retrieves oEmbed data from Sellfy for a store or product URL.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sellfy/actions/get-oembed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://demo.sellfy.store/p/bottle-mockup/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sellfy/actions/get-oembed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://demo.sellfy.store/p/bottle-mockup/"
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
      "authorName": "Ava Chen",
      "authorUrl": "https://example.com",
      "html": "string",
      "id": "string",
      "providerName": "Ava Chen",
      "providerUrl": "https://example.com",
      "thumbnailHeight": 1,
      "thumbnailUrl": "https://example.com",
      "thumbnailWidth": 1,
      "title": "string",
      "type": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get oEmbed action reference](actions/get-oembed.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sellfy/latest/actions/get-oembed).
