# BrowserAct Universal API Examples

These examples use the MindCloud API key and BrowserAct connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Official Workflow Templates

Retrieves official workflow templates from BrowserAct.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/list-official-workflow-templates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/list-official-workflow-templates/run', {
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
      "detailUrl": "https://example.com",
      "name": "Ava Chen",
      "recommendDesc": "string",
      "templateId": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Official Workflow Templates action reference](actions/list-official-workflow-templates.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/browserAct/latest/actions/list-official-workflow-templates).

## Cancel Running Task

Updates a running task in BrowserAct to cancel execution.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/cancel-running-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/cancel-running-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
  "data": [],
  "meta": {}
}
```

See the full [Cancel Running Task action reference](actions/cancel-running-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/browserAct/latest/actions/cancel-running-task).
