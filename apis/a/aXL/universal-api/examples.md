# AXL Universal API Examples

These examples use the MindCloud API key and AXL connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Courses



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aXL/actions/get-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields": "{id,name,isPublished}"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aXL/actions/get-courses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields": "{id,name,isPublished}"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Get Courses action reference](actions/get-courses.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aXL/latest/actions/get-courses).
