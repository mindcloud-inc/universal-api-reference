# Cradl AI: List Agent Runs

Retrieves all agent runs from Cradl AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cradlAI/actions/list-agent-runs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cradl AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cradlAI/actions/list-agent-runs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cradlAI/actions/list-agent-runs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes | Identifier of the agent whose runs to list. |
| `history` | string | no | History filter for runs. |
| `status` | string | no | Status filter for runs. |
| `sort` | string | no | Sort order for runs. |
| `createdTimeAfter` | date | no | Return runs created after this timestamp. |
| `createdTimeBefore` | date | no | Return runs created before this timestamp. |
| `updatedTimeAfter` | date | no | Return runs updated after this timestamp. |
| `updatedTimeBefore` | date | no | Return runs updated before this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentId": "string",
      "createdBy": "string",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "events": [
        {}
      ],
      "resourceIds": [
        "string"
      ],
      "runId": "string",
      "status": "string",
      "updatedBy": "string",
      "updatedTime": "2026-05-07T12:00:00.000Z",
      "variablesFileUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentId` | string | Agent identifier. |
| `createdBy` | string | User who created the run. |
| `createdTime` | date | Timestamp when the run was created. |
| `events` | array<object> | Events produced by the run. |
| `resourceIds` | array<string> | Resources associated with the run. |
| `runId` | string | Run identifier. |
| `status` | string | Run status. |
| `updatedBy` | string | User who last updated the run. |
| `updatedTime` | date | Timestamp when the run was last updated. |
| `variablesFileUrl` | string | URL to the run variables file. |

## Native endpoint

Through the native Cradl AI API, this operation is `GET /agents/:agentId/runs` (base URL `https://api.cradl.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-agent-runs.md) for the provider-specific parameters and requirements.

