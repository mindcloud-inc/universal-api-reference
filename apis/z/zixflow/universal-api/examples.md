# Zixflow Universal API Examples

These examples use the MindCloud API key and Zixflow connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get List of Workspace Members

Retrieves workspace members from Zixflow.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-list-of-workspace-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-list-of-workspace-members/run', {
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
      "data": [
        "string"
      ],
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

See the full [Get List of Workspace Members action reference](actions/get-list-of-workspace-members.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zixflow/latest/actions/get-list-of-workspace-members).

## Create Activity

Creates a new activity in Zixflow.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/create-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iconType": "string",
    "iconValue": "string",
    "name": "Ava Chen",
    "scheduleAt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/create-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iconType": "string",
      "iconValue": "string",
      "name": "Ava Chen",
      "scheduleAt": "string"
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
      "data": {},
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

See the full [Create Activity action reference](actions/create-activity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zixflow/latest/actions/create-activity).
