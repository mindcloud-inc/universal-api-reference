# Invision Community Universal API Examples

These examples use the MindCloud API key and Invision Community connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Community Info



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-community-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-community-info/run', {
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
      "communityName": "Ava Chen",
      "communityUrl": "https://example.com",
      "ipsApplications": [
        "Ava Chen"
      ],
      "ipsVersion": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Community Info action reference](actions/get-community-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/invisionCommunity/latest/actions/get-community-info).
