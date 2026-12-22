# Planet Money Podcast Universal API Examples

These examples use the MindCloud API key and Planet Money Podcast connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get About Page

Retrieves NPR's About Planet Money page.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planetMoneyPodcast/actions/get-about-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planetMoneyPodcast/actions/get-about-page/run', {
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
      "data": {
        "data": [
          1
        ],
        "type": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Get About Page action reference](actions/get-about-page.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/planetMoneyPodcast/latest/actions/get-about-page).
