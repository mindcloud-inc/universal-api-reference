# Teamhood: List Workspace Boards

Retrieves boards for a Teamhood workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-workspace-boards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamhood `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-workspace-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-workspace-boards/run', {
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
| `workspaceId` | string | no | The Teamhood workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "boards": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boards` | array<object> | Boards in the requested Teamhood workspace. |

## Native endpoint

Through the native Teamhood API, this operation is `GET /workspaces/:workspaceId/boards` (base URL `https://api-mindcloud1.teamhood.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-boards.md) for the provider-specific parameters and requirements.

