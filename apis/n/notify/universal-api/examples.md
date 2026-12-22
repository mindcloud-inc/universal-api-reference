# Notify Universal API Examples

These examples use the MindCloud API key and Notify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Channel Info

Retrieves current channel details from Notify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notify/actions/get-current-channel-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notify/actions/get-current-channel-info/run', {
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
      "channel_page": "string",
      "channelId": "string",
      "endpoint": "string",
      "messages": [
        {}
      ],
      "pubKey": "string",
      "time": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current Channel Info action reference](actions/get-current-channel-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/notify/latest/actions/get-current-channel-info).

## Create Channel

Creates a new channel in Notify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notify/actions/create-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notify/actions/create-channel/run', {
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
      "channel_page": "string",
      "channelId": "string",
      "endpoint": "string",
      "messages": [
        {}
      ],
      "pubKey": "string",
      "time": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Channel action reference](actions/create-channel.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/notify/latest/actions/create-channel).
