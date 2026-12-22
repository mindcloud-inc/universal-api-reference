# WebWork Time Tracker Universal API Examples

These examples use the MindCloud API key and WebWork Time Tracker connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Workspaces

Retrieves workspaces from WebWork Time Tracker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-workspaces/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/list-workspaces/run', {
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
      "activatedAt": "string",
      "createdAt": "string",
      "id": 1,
      "ownerId": 1,
      "role": "string",
      "status": "string",
      "userId": 1,
      "workspaceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Workspaces action reference](actions/list-workspaces.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webWorkTimeTracker/latest/actions/list-workspaces).

## Approve Time Request

Approves a time request in WebWork Time Tracker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/approve-time-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timeRequestId": "string",
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webWorkTimeTracker/actions/approve-time-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timeRequestId": "string",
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
  "data": [],
  "meta": {}
}
```

See the full [Approve Time Request action reference](actions/approve-time-request.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webWorkTimeTracker/latest/actions/approve-time-request).
