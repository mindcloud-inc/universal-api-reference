# VdoCipher Universal API Examples

These examples use the MindCloud API key and VdoCipher connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Videos

Lists videos in VdoCipher.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/list-videos/run', {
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
      "count": 1,
      "rows": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Videos action reference](actions/list-videos.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vdoCipher/latest/actions/list-videos).

## Add Video Tags

Adds tags to videos in VdoCipher.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/add-video-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/add-video-tags/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Add Video Tags action reference](actions/add-video-tags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vdoCipher/latest/actions/add-video-tags).
