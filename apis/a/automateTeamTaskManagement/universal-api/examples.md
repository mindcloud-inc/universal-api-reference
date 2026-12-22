# Automate Team - Task Management Universal API Examples

These examples use the MindCloud API key and Automate Team - Task Management connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Task Counts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/get-task-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/get-task-counts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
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
      "completed_count": 1,
      "completed_in_time_count": 1,
      "delayed_count": 1,
      "in_progress_count": 1,
      "overdue_count": 1,
      "pending_count": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Task Counts action reference](actions/get-task-counts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/automateTeamTaskManagement/latest/actions/get-task-counts).
