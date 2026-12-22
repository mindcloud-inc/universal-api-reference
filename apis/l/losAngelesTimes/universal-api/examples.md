# Los Angeles Times Universal API Examples

These examples use the MindCloud API key and Los Angeles Times connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Business Stories

Retrieves Los Angeles Times business stories.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/losAngelesTimes/actions/list-business-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/losAngelesTimes/actions/list-business-stories/run', {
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
      "content:encoded": {},
      "dc:creator": "string",
      "description": {},
      "guid": "string",
      "link": "https://example.com",
      "media:content": {},
      "pubDate": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Business Stories action reference](actions/list-business-stories.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/losAngelesTimes/latest/actions/list-business-stories).
