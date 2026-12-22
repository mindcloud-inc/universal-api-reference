# Teamwork Projects Universal API Examples

These examples use the MindCloud API key and Teamwork Projects connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Project Task List Report

Generates a project task list report in Teamwork Projects.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/generate-project-task-list-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/generate-project-task-list-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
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
      "html": "string"
    }
  ],
  "meta": {}
}
```

See the full [Generate Project Task List Report action reference](actions/generate-project-task-list-report.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/teamworkProjects/latest/actions/generate-project-task-list-report).
