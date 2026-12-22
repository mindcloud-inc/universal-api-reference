# Fliz Universal API Examples

These examples use the MindCloud API key and Fliz connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get video

Retrieves a video from your Fliz account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliz/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fliz/actions/get-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "category": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "error": {},
      "format": "string",
      "id": "string",
      "lang": "string",
      "music": {},
      "remotionConfiguration": {},
      "step": "string",
      "title": "string",
      "url": "https://example.com",
      "voiceId": "string",
      "watermark": {}
    }
  ],
  "meta": {}
}
```

See the full [Get video action reference](actions/get-video.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fliz/latest/actions/get-video).

## Create video

Creates a new video in Fliz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliz/actions/create-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "description": "string",
    "format": "0",
    "lang": "en"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fliz/actions/create-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "description": "string",
      "format": "0",
      "lang": "en"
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
      "cost": 1,
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create video action reference](actions/create-video.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fliz/latest/actions/create-video).
