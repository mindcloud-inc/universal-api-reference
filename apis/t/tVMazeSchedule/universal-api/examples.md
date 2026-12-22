# TVMaze Schedule Universal API Examples

These examples use the MindCloud API key and TVMaze Schedule connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Alternate List

Retrieves an alternate list from TVMaze.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-alternate-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-alternate-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "_links": {},
      "broadcast_premiere": true,
      "country_premiere": true,
      "dvd_release": true,
      "id": 1,
      "language": {},
      "language_premiere": true,
      "network": {},
      "streaming_premiere": true,
      "url": "https://example.com",
      "verbatim_order": true,
      "webChannel": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Alternate List action reference](actions/get-alternate-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tVMazeSchedule/latest/actions/get-alternate-list).
