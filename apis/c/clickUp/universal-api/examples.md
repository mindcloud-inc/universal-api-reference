# ClickUp Universal API Examples

These examples use the MindCloud API key and ClickUp connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Authorized Workspaces

View the Workspaces available to the authenticated user.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/list-authorized-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/list-authorized-workspaces/run', {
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
      "avatar": "string",
      "color": "string",
      "id": "string",
      "members": [
        {
          "user": {
            "color": "string",
            "customRole": "string",
            "dateInvited": "2026-05-07T12:00:00.000Z",
            "dateJoined": "2026-05-07T12:00:00.000Z",
            "email": "ava@example.com",
            "id": 1,
            "initials": "string",
            "lastActive": "2026-05-07T12:00:00.000Z",
            "profilePicture": "string",
            "role": 1,
            "username": "Ava Chen"
          }
        }
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Authorized Workspaces action reference](actions/list-authorized-workspaces.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clickUp/latest/actions/list-authorized-workspaces).

## Create List

Creates a new List in a ClickUp Folder.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/create-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "folderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/create-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "folderId": "string"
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
      "assignee": {
        "color": "string",
        "id": 1,
        "initials": "string",
        "profilePicture": "string",
        "username": "Ava Chen"
      },
      "content": "string",
      "dueDate": "string",
      "dueDateTime": true,
      "folder": {
        "access": true,
        "hidden": true,
        "id": "string",
        "name": "Ava Chen"
      },
      "id": "string",
      "inboundAddress": "string",
      "name": "Ava Chen",
      "orderindex": 1,
      "priority": {
        "color": "string",
        "priority": "string"
      },
      "space": {
        "access": true,
        "id": "string",
        "name": "Ava Chen"
      },
      "startDate": "string",
      "startDateTime": "string",
      "status": {
        "color": "string",
        "hideLabel": true,
        "status": "string"
      },
      "statuses": [
        {
          "color": "string",
          "id": "string",
          "orderindex": 1,
          "status": "string",
          "type": "string"
        }
      ],
      "taskCount": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create List action reference](actions/create-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clickUp/latest/actions/create-list).
