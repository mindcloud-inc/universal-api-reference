# Zaia: List Executions

Retrieves executions from your Zaia workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-executions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zaia `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-executions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-executions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Execution creation timestamp. |
| `id` | string | Execution UUID. |
| `status` | string | Execution status. |
| `updatedAt` | date | Execution update timestamp. |
| `workspaceId` | string | Workspace UUID associated with the execution. |

## Native endpoint

Through the native Zaia API, this operation is `GET /api/v1/executions` (base URL `https://api.endless.zaia.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-executions.md) for the provider-specific parameters and requirements.

