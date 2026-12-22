# TOPdesk Universal API Examples

These examples use the MindCloud API key and TOPdesk connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Incident Statuses

Retrieves available incident statuses from TOPdesk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/list-incident-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/list-incident-statuses/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Incident Statuses action reference](actions/list-incident-statuses.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tOPdesk/latest/actions/list-incident-statuses).

## Add Incident Time Spent

Creates a time spent entry for an incident in TOPdesk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/add-incident-time-spent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "timeSpent": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tOPdesk/actions/add-incident-time-spent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "timeSpent": 1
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
      "creationDate": "2026-05-07T12:00:00.000Z",
      "entryDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "notes": "string",
      "status": 1,
      "timeSpent": 1
    }
  ],
  "meta": {}
}
```

See the full [Add Incident Time Spent action reference](actions/add-incident-time-spent.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tOPdesk/latest/actions/add-incident-time-spent).
