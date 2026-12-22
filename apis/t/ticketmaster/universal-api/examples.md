# Ticketmaster Universal API Examples

These examples use the MindCloud API key and Ticketmaster connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Events

Finds events in Ticketmaster by location, date, and availability.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
  "data": [
    {
      "classifications": [
        {}
      ],
      "dates": {},
      "id": "string",
      "images": [
        {}
      ],
      "info": "string",
      "locale": "string",
      "location": {},
      "name": "Ava Chen",
      "pleaseNote": "string",
      "seatmap": {},
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Events action reference](actions/list-events.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ticketmaster/latest/actions/list-events).
