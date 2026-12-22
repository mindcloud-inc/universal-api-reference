# Seqera: List Organization Workspaces

Retrieves organization workspaces from Seqera.

```
POST https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-organization-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seqera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-organization-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-organization-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "workspaces": [
        {
          "description": "string",
          "fullName": "Ava Chen",
          "id": 1,
          "name": "Ava Chen",
          "visibility": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `workspaces` | array<object> | Organization workspaces. |
| `workspaces[].description` | string | Workspace description. |
| `workspaces[].fullName` | string | Full workspace name. |
| `workspaces[].id` | number | Workspace ID. |
| `workspaces[].name` | string | Workspace name. |
| `workspaces[].visibility` | string | Workspace visibility. |

## Native endpoint

Through the native Seqera API, this operation is `GET /orgs/:orgId/workspaces` (base URL `https://api.cloud.seqera.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-workspaces.md) for the provider-specific parameters and requirements.

