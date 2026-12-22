# Shields.io Universal API Examples

These examples use the MindCloud API key and Shields.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Static Badge

Retrieves a custom static badge image from Shields.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-static-badge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "badgeContent": "build-passing-brightgreen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-static-badge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "badgeContent": "build-passing-brightgreen"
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Generate Static Badge action reference](actions/generate-static-badge.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/shieldsio/latest/actions/generate-static-badge).
