# Microsoft 365 Calendar Universal API Examples

These examples use the MindCloud API key and Microsoft 365 Calendar connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Calendars

Retrieves calendars from Microsoft 365 Calendar.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/list-calendars/run', {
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
      "canEdit": true,
      "canShare": true,
      "color": "string",
      "id": "string",
      "isDefaultCalendar": true,
      "isRemovable": true,
      "name": "Ava Chen",
      "owner": {
        "address": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

See the full [List Calendars action reference](actions/list-calendars.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/microsoft365Calendar/latest/actions/list-calendars).

## Accept Event

Accepts an event invitation in Microsoft 365 Calendar.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/accept-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "AAMkAG..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/accept-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "AAMkAG..."
    }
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

See the full [Accept Event action reference](actions/accept-event.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/microsoft365Calendar/latest/actions/accept-event).
