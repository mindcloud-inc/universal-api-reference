# Is It Christmas? Universal API Examples

These examples use the MindCloud API key and Is It Christmas? connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Christmases



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/isItChristmas/actions/list-christmases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/isItChristmas/actions/list-christmases/run', {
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
      "answer": "string",
      "christmas": true,
      "christmas_day": "2026-05-07T12:00:00.000Z",
      "christmas_time": 1,
      "country": "string",
      "country_names": [
        "Ava Chen"
      ],
      "id": "string",
      "timezone": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

See the full [List Christmases action reference](actions/list-christmases.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/isItChristmas/latest/actions/list-christmases).
