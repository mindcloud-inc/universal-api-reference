# Harpoon Universal API Examples

These examples use the MindCloud API key and Harpoon connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Projects

Retrieves projects from Harpoon.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-projects/run', {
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
      "actual_rate": 1,
      "budget": 1,
      "budget_remaining": 1,
      "budget_reset": "string",
      "budget_used": 1,
      "client": {},
      "client_id": 1,
      "collected": 1,
      "cost": 1,
      "end": "string",
      "end_date": "2026-05-07T12:00:00.000Z",
      "hours": 1,
      "hours_budget": "string",
      "hours_budget_percentage": 1,
      "hours_recorded": "string",
      "id": 1,
      "name": "Ava Chen",
      "profit": 1,
      "start": "string",
      "start_date": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "team_id": 1,
      "total_hours_recorded": 1,
      "track_unbilled_fixed_expected_revenue": true,
      "track_unbilled_hours_expected_revenue": true,
      "type": "string",
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Projects action reference](actions/list-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/harpoon/latest/actions/list-projects).

## Clone Time Entry

Clones a time entry in Harpoon with zero hours.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/clone-time-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/clone-time-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "billed_status": "string",
      "cost": 1,
      "date": "string",
      "description": "string",
      "hours": 1,
      "id": "string",
      "profile_id": "string",
      "project_id": "string",
      "quantity": 1,
      "seconds": 1,
      "seconds_running": 1,
      "task_id": "string",
      "team_id": "string",
      "timer_status": "string",
      "user_id": "string",
      "value": 1,
      "yield": 1
    }
  ],
  "meta": {}
}
```

See the full [Clone Time Entry action reference](actions/clone-time-entry.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/harpoon/latest/actions/clone-time-entry).
