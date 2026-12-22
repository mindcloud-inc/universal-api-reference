# Allscreenshots Universal API Examples

These examples use the MindCloud API key and Allscreenshots connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Schedules

Retrieves recurring screenshot schedules from Allscreenshots.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/list-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/list-schedules/run', {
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
      "lastRunAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nextRunAt": "2026-05-07T12:00:00.000Z",
      "schedule": "string",
      "scheduleId": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Schedules action reference](actions/list-schedules.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/allscreenshots/latest/actions/list-schedules).

## Create Async Screenshot Job

Creates a new async screenshot job in Allscreenshots.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/create-async-screenshot-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/allscreenshots/actions/create-async-screenshot-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "status": "string",
      "statusUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Async Screenshot Job action reference](actions/create-async-screenshot-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/allscreenshots/latest/actions/create-async-screenshot-job).
