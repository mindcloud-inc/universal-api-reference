# Deepset Universal API Examples

These examples use the MindCloud API key and Deepset connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Read Current User

Retrieves the current user from Deepset.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepset/actions/read-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepset/actions/read-current-user/run', {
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
      "deleted": true,
      "email": "ava@example.com",
      "family_name": "Ava Chen",
      "given_name": "Ava Chen",
      "oauth_id": "string",
      "oauth_provider": "string",
      "organization": {
        "gpu_enabled": true,
        "local_builder_enabled": true,
        "max_workspaces": 1,
        "name": "Ava Chen",
        "organization_id": "string",
        "organization_type": "string",
        "role": "string",
        "workspaces": [
          {
            "name": "Ava Chen",
            "role": "string",
            "role_id": "string"
          }
        ]
      },
      "user_id": "string",
      "userflow_signature": "string"
    }
  ],
  "meta": {}
}
```

See the full [Read Current User action reference](actions/read-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/deepset/latest/actions/read-current-user).
