# Vadootv Universal API Examples

These examples use the MindCloud API key and Vadootv connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get my balance

Retrieves your current credit balance from Vadootv.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-my-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-my-balance/run', {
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
      "credits": 1
    }
  ],
  "meta": {}
}
```

See the full [Get my balance action reference](actions/get-my-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vadootv/latest/actions/get-my-balance).

## Add captions

Creates a captioned video in Vadootv.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/add-captions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/video.mp4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/add-captions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/video.mp4"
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
      "vid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add captions action reference](actions/add-captions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vadootv/latest/actions/add-captions).
