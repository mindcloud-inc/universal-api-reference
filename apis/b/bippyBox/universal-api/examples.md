# BippyBox Universal API Examples

These examples use the MindCloud API key and BippyBox connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Data

Retrieves BippyBox account data, devices, colors, and audio files.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/get-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/get-user-data/run', {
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
      "audioFiles": [
        {}
      ],
      "claimedDevices": [
        {}
      ],
      "colors": [
        {}
      ],
      "createdAt": {
        "_nanoseconds": 1,
        "_seconds": 1
      },
      "email": "ava@example.com",
      "firstname": "Ava",
      "isAdmin": true,
      "lastname": "Chen",
      "thingsboardCustomerId": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Data action reference](actions/get-user-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bippyBox/latest/actions/get-user-data).

## Trigger BippyBox

Triggers a BippyBox device with audio and color.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/trigger-bippybox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string",
    "deviceId": "string",
    "url": "https://example.com",
    "color": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bippyBox/actions/trigger-bippybox/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string",
      "deviceId": "string",
      "url": "https://example.com",
      "color": "string"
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
      "error": "string",
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Trigger BippyBox action reference](actions/trigger-bippybox.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bippyBox/latest/actions/trigger-bippybox).
