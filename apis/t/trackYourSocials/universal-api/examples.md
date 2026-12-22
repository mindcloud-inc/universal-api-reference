# TrackYourSocials Universal API Examples

These examples use the MindCloud API key and TrackYourSocials connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Post Analytics

Retrieves engagement metrics for a social media post from TrackYourSocials.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/get-post-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaLink": "https://instagram.com/p/ABC123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/get-post-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaLink": "https://instagram.com/p/ABC123"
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
      "comments": 1,
      "Likes": 1,
      "platform": "string",
      "post": "string",
      "success": true,
      "thumbnail": "string",
      "views": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Post Analytics action reference](actions/get-post-analytics.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trackYourSocials/latest/actions/get-post-analytics).
