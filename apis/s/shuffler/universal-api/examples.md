# Shuffler Universal API Examples

These examples use the MindCloud API key and Shuffler connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Apps

Retrieves apps from Shuffler.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-apps/run', {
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
      "activated": true,
      "appVersion": "string",
      "id": "string",
      "name": "Ava Chen",
      "verified": true
    }
  ],
  "meta": {}
}
```

See the full [List Apps action reference](actions/list-apps.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/shuffler/latest/actions/list-apps).

## Abort Workflow Execution

Aborts a workflow execution in Shuffler.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/abort-workflow-execution/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "executionId": "string",
    "workflowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/abort-workflow-execution/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "executionId": "string",
      "workflowId": "string"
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Abort Workflow Execution action reference](actions/abort-workflow-execution.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/shuffler/latest/actions/abort-workflow-execution).
