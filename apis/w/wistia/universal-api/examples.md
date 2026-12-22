# Wistia Universal API Examples

These examples use the MindCloud API key and Wistia connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Account

Retrieves the current Wistia account details.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wistia/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wistia/actions/get-current-account/run', {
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
      "channelCount": 1,
      "folderCount": 1,
      "id": 1,
      "mediaCount": 1,
      "name": "Ava Chen",
      "url": "https://example.com",
      "videoLimit": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Current Account action reference](actions/get-current-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wistia/latest/actions/get-current-account).

## Archive Media

Archives one or more media items in Wistia.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wistia/actions/archive-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaHashedIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wistia/actions/archive-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaHashedIds[]": ["string"]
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
      "backgroundJobStatus": {
        "id": 1,
        "status": "string"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Archive Media action reference](actions/archive-media.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wistia/latest/actions/archive-media).
