# Week Plan Universal API Examples

These examples use the MindCloud API key and Week Plan connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Workspaces



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-workspaces/run', {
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
      "Description": "string",
      "IsArchived": true,
      "Name": "Ava Chen",
      "StartOfWeek": 1,
      "UserCanAdministrate": true,
      "WorkspaceId": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Workspaces action reference](actions/get-workspaces.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weekPlan/latest/actions/get-workspaces).

## Add User Email



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/add-user-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/add-user-email/run', {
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
      "Email": "ava@example.com",
      "EmailVerified": true,
      "Message": "string",
      "UserId": 1
    }
  ],
  "meta": {}
}
```

See the full [Add User Email action reference](actions/add-user-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weekPlan/latest/actions/add-user-email).
