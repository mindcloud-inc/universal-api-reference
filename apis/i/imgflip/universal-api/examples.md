# Imgflip Universal API Examples

These examples use the MindCloud API key and Imgflip connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Popular Memes



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/list-popular-memes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/list-popular-memes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "box_count": 1,
      "captions": 1,
      "height": 1,
      "id": "string",
      "name": "Ava Chen",
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

See the full [List Popular Memes action reference](actions/list-popular-memes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/imgflip/latest/actions/list-popular-memes).

## Caption Image



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/caption-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string",
    "text0": "string",
    "text1": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/caption-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string",
      "text0": "string",
      "text1": "string"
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
      "page_url": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Caption Image action reference](actions/caption-image.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/imgflip/latest/actions/caption-image).
