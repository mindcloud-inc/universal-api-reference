# TikTok Accounts Universal API Examples

These examples use the MindCloud API key and TikTok Accounts connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Info

Retrieves profile information for the authenticated user in TikTok.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokAccounts/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields": "open_id,avatar_url,display_name"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikTokAccounts/actions/get-user-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields": "open_id,avatar_url,display_name"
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
      "avatar_large_url": "https://example.com",
      "avatar_url": "https://example.com",
      "avatar_url_100": "https://example.com",
      "display_name": "Ava Chen",
      "open_id": "string",
      "union_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User Info action reference](actions/get-user-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tikTokAccounts/latest/actions/get-user-info).
