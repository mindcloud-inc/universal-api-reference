# NeetoInvoice: Update Project User

Updates a project user in NeetoInvoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/update-project-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NeetoInvoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/update-project-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/update-project-user/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | no | Project identifier. |
| `projectUserId` | string | no | Project user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "projectUser": {
        "id": "string",
        "projectId": "string",
        "role": "string",
        "updatedAt": "string",
        "userId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `projectUser.id` | string |  |
| `projectUser.projectId` | string |  |
| `projectUser.role` | string |  |
| `projectUser.updatedAt` | string |  |
| `projectUser.userId` | string |  |

## Native endpoint

Through the native NeetoInvoice API, this operation is `PATCH /projects/{project_id}/project_users/{project_user_id}` (base URL `https://{{credentials.workspaceSubdomain}}.neetoinvoice.com/api/external/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project-user.md) for the provider-specific parameters and requirements.

