# GanttPRO Universal API Examples

These examples use the MindCloud API key and GanttPRO connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Projects

Retrieves projects from your GanttPRO account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-projects/run', {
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
      "id": 1,
      "isArchived": 1,
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "projectId": 1
    }
  ],
  "meta": {}
}
```

See the full [List Projects action reference](actions/list-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ganttPRO/latest/actions/list-projects).

## Assign Resource To Task

Assigns resources to an existing GanttPRO task.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/assign-resource-to-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": 1,
    "resources[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/assign-resource-to-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": 1,
      "resources[]": [{}]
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Assign Resource To Task action reference](actions/assign-resource-to-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ganttPRO/latest/actions/assign-resource-to-task).
