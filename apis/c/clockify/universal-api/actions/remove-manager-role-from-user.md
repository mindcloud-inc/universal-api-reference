# Clockify: Remove Manager Role from User

Removes the manager role from a user in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/remove-manager-role-from-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/remove-manager-role-from-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string",
    "userId": "string",
    "entityId": "string",
    "role": "PROJECT_MANAGER"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/remove-manager-role-from-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string",
      "userId": "string",
      "entityId": "string",
      "role": "PROJECT_MANAGER"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<string> | yes |  |
| `userId` | string<string> | yes |  |
| `entityId` | string | yes |  |
| `role` | list<string> | yes | One of: `PROJECT_MANAGER`, `TEAM_MANAGER`, `WORKSPACE_ADMIN`. |
| `sourceType` | list<string> | no | One of: `USER_GROUP`. Example: `STANDARD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entityId": "string",
      "role": "string",
      "sourceType": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entityId` | string | The identifier of the related entity scope. |
| `role` | string | The role that was removed. |
| `sourceType` | string | The source type associated with the removed role. |
| `userId` | string | The identifier of the user whose manager role was removed. |

## Native endpoint

Through the native Clockify API, this operation is `DELETE workspaces/:workspaceId/users/:userId/roles` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-manager-role-from-user.md) for the provider-specific parameters and requirements.

