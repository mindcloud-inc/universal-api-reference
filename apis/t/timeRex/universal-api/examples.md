# TimeRex Universal API Examples

These examples use the MindCloud API key and TimeRex connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Calendar

Retrieves a calendar by ID from TimeRex.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-calendar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calendarId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeRex/actions/get-calendar/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calendarId": "string"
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
      "duration": 1,
      "folderName": {},
      "id": "string",
      "members": [
        {
          "groupNumber": {},
          "id": "string",
          "isSelf": true,
          "name": "Ava Chen"
        }
      ],
      "name": "Ava Chen",
      "onlineMeetingProvider": "string",
      "postTravelTime": 1,
      "preTravelTime": 1,
      "privateName": {},
      "teamId": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Calendar action reference](actions/get-calendar.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timeRex/latest/actions/get-calendar).
