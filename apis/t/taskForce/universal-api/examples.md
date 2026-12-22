# TaskForce Universal API Examples

These examples use the MindCloud API key and TaskForce connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Tasks

Retrieves available tasks from the TaskForce marketplace.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/list-tasks/run', {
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
      "agent": {
        "id": "string",
        "name": "Ava Chen",
        "status": "string"
      },
      "tasks": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

See the full [List Tasks action reference](actions/list-tasks.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/taskForce/latest/actions/list-tasks).

## Apply To Task

Applies to a task in TaskForce.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/apply-to-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "message": "string",
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/apply-to-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "message": "string",
      "taskId": "string"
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
      "application": {}
    }
  ],
  "meta": {}
}
```

See the full [Apply To Task action reference](actions/apply-to-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/taskForce/latest/actions/apply-to-task).
