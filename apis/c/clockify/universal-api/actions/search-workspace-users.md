# Clockify: Search Workspace Users

Finds workspace users in Clockify by filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/search-workspace-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/search-workspace-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/search-workspace-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes | Workspace identifier from Clockify. |
| `name` | string | no | Filter users by name. |
| `email` | string | no | Filter users by email. |
| `status` | list<string> | no | Filter by workspace membership statuses. One of: `ACTIVE`, `ALL`, `DECLINED`, `INACTIVE`, `PENDING`. |
| `accountStatuses` | list<string> | no | Filter by account statuses. One of: `ACTIVE`, `DELETED`, `LIMITED`, `LIMITED_DELETED`, `NOT_REGISTERED`, `PENDING_EMAIL_VERIFICATION`. Accepts multiple values as an array. |
| `includeRoles` | boolean | no | Include role information in response. |
| `memberships` | list<string> | no | Filter by memberships. One of: `ALL`, `NONE`, `PROJECT`, `USERGROUP`, `WORKSPACE`. |
| `projectId` | string | no | Filter by project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeWorkspace": "string",
      "defaultWorkspace": "string",
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "profilePicture": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeWorkspace` | string |  |
| `defaultWorkspace` | string |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `profilePicture` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `POST workspaces/:workspaceId/users/info` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-workspace-users.md) for the provider-specific parameters and requirements.

