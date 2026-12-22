# Shuffll: Delete Assets

Deletes existing assets from Shuffll.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/delete-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/delete-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetIds[]": [
      "string"
    ],
    "organizationId": "69cac8104c4a701fd26271a1",
    "workspaceId": "69cac8104c4a701fd26271a5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/delete-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetIds[]": ["string"],
      "organizationId": "69cac8104c4a701fd26271a1",
      "workspaceId": "69cac8104c4a701fd26271a5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetIds[]` | array<string> | yes | Asset ids to delete. |
| `organizationId` | string | yes | Shuffll organization id. Default: `69cac8104c4a701fd26271a1`. |
| `workspaceId` | string | yes | Shuffll workspace id. Default: `69cac8104c4a701fd26271a5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assetCount": 1,
      "branding": {},
      "id": "string",
      "isDefaultForUser": true,
      "isMaster": true,
      "name": "Ava Chen",
      "projectCount": 1,
      "templateCount": 1,
      "userCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assetCount` | number | Asset count. |
| `branding` | object | Workspace branding. |
| `id` | string | Workspace id. |
| `isDefaultForUser` | boolean | Whether this is the default workspace for the user. |
| `isMaster` | boolean | Whether this is the master workspace. |
| `name` | string | Workspace name. |
| `projectCount` | number | Project count. |
| `templateCount` | number | Template count. |
| `userCount` | number | User count. |

## Native endpoint

Through the native Shuffll API, this operation is `DELETE /auth/organization/:organizationId/workspace/:workspaceId/assets` (base URL `https://api.shuffll.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-assets.md) for the provider-specific parameters and requirements.

