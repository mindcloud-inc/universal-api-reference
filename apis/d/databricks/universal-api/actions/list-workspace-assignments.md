# Databricks: List Workspace Assignments

Retrieves workspace assignments from Databricks for a workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspace-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Databricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspace-assignments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspace-assignments/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | number | yes | The workspace ID for the account. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "permissions": [
        "string"
      ],
      "principal": {
        "display_name": "Ava Chen",
        "group_name": "Ava Chen",
        "principal_id": 1,
        "service_principal_name": "Ava Chen",
        "user_name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string | Error response associated with a workspace permission assignment, if any. |
| `permissions` | array<string> | The permissions level of the principal. |
| `principal` | object | Information about the principal assigned to the workspace. |
| `principal.display_name` | string | The display name of the principal. |
| `principal.group_name` | string | The group name of the group. Present only if the principal is a group. |
| `principal.principal_id` | number | The unique, opaque id of the principal. |
| `principal.service_principal_name` | string | The name of the service principal. Present only if the principal is a service principal. |
| `principal.user_name` | string | The username of the user. Present only if the principal is a user. |

## Native endpoint

Through the native Databricks API, this operation is `GET /api/2.0/accounts/{{credentials.accountId}}/workspaces/:workspaceId/permissionassignments` (base URL `https://accounts.cloud.databricks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-assignments.md) for the provider-specific parameters and requirements.

