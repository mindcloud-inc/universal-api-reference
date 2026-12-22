# Hippo Video Universal API Examples

These examples use the MindCloud API key and Hippo Video connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Video Categories

Retrieves video categories from Hippo Video.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-video-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-video-categories/run', {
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
      "categories": [
        [
          {}
        ]
      ],
      "code": 1
    }
  ],
  "meta": {}
}
```

See the full [List Video Categories action reference](actions/list-video-categories.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hippoVideo/latest/actions/list-video-categories).

## Generate Bulk Personalized Video Tracking IDs

Creates bulk personalized video tracking IDs in Hippo Video.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/generate-bulk-personalized-video-tracking-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": 1,
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/generate-bulk-personalized-video-tracking-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": 1,
      "file": "string"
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
      "code": 1,
      "msg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Generate Bulk Personalized Video Tracking IDs action reference](actions/generate-bulk-personalized-video-tracking-ids.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hippoVideo/latest/actions/generate-bulk-personalized-video-tracking-ids).
