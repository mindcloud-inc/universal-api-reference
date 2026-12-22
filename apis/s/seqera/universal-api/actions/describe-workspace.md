# Seqera: Describe Workspace

Retrieves workspace details from Seqera.

```
POST https://connect.mindcloud.co/v2/universal/apps/seqera/actions/describe-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seqera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/describe-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": 1,
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seqera/actions/describe-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": 1,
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
| `orgId` | number | yes |  |
| `workspaceId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "workspace": {
        "dateCreated": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "fullName": "Ava Chen",
        "id": 1,
        "lastUpdated": "2026-05-07T12:00:00.000Z",
        "name": "Ava Chen",
        "visibility": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `workspace` | object | Workspace details. |
| `workspace.dateCreated` | date | Workspace creation timestamp. |
| `workspace.description` | string | Workspace description. |
| `workspace.fullName` | string | Full workspace name. |
| `workspace.id` | number | Workspace ID. |
| `workspace.lastUpdated` | date | Workspace update timestamp. |
| `workspace.name` | string | Workspace name. |
| `workspace.visibility` | string | Workspace visibility. |

## Native endpoint

Through the native Seqera API, this operation is `GET /orgs/:orgId/workspaces/:workspaceId` (base URL `https://api.cloud.seqera.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-workspace.md) for the provider-specific parameters and requirements.

