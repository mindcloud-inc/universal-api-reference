# OpnForm: Update Workspace User Role

Updates a user's role in an OpnForm workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/opnForm/actions/update-workspace-user-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpnForm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/opnForm/actions/update-workspace-user-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1,
    "userId": 1,
    "role": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/opnForm/actions/update-workspace-user-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1,
      "userId": 1,
      "role": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | number | yes |  |
| `userId` | number | yes |  |
| `role` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `type` | string |  |

## Native endpoint

Through the native OpnForm API, this operation is `PUT /open/workspaces/:workspaceId/users/:userId/update-role` (base URL `https://api.opnform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workspace-user-role.md) for the provider-specific parameters and requirements.

