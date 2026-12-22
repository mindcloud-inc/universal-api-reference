# iLovePDFv2 Universal API Examples

These examples use the MindCloud API key and iLovePDFv2 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Tasks



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/list-tasks/run', {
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
      "created": "2026-05-07T12:00:00.000Z",
      "download_filename": "Ava Chen",
      "server": "string",
      "status": "string",
      "task": "string",
      "tool": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Tasks action reference](actions/list-tasks.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iLovePDFv2/latest/actions/list-tasks).

## Connect Task

Creates a follow-up task from an iLovePDFv2 task.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/connect-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "server": "string",
    "task": "string",
    "tool": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/connect-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "server": "string",
      "task": "string",
      "tool": "string"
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
      "files": [
        {}
      ],
      "task": "string"
    }
  ],
  "meta": {}
}
```

See the full [Connect Task action reference](actions/connect-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iLovePDFv2/latest/actions/connect-task).
