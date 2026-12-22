# Shuffll: List Workspace Templates

Retrieves workspace templates from Shuffll.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-workspace-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-workspace-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "69cac8104c4a701fd26271a1",
    "workspaceId": "69cac8104c4a701fd26271a5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-workspace-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `organizationId` | string | yes | Shuffll organization id. Default: `69cac8104c4a701fd26271a1`. |
| `workspaceId` | string | yes | Shuffll workspace id. Default: `69cac8104c4a701fd26271a5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Template description. |
| `id` | string | Template id. |
| `name` | string | Template name. |

## Native endpoint

Through the native Shuffll API, this operation is `GET /auth/organization/:organizationId/workspace/:workspaceId/templates` (base URL `https://api.shuffll.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-templates.md) for the provider-specific parameters and requirements.

