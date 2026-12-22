# Dify: List Workflow Logs

Retrieves workflow logs from Dify.

```
POST https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-workflow-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-workflow-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-workflow-logs/run', {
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
| `page` | number | no | Page number to return. |
| `keyword` | string | no | Keyword filter for workflow logs. |
| `status` | string | no | Workflow run status filter. |
| `createdAtBefore` | string | no | Return logs created before this timestamp. |
| `createdAtAfter` | string | no | Return logs created after this timestamp. |
| `createdByEndUserSessionId` | string | no | Filter by end-user session ID. |
| `createdByAccount` | string | no | Filter by creator account. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "createdByAccount": "string",
      "createdByEndUser": {},
      "createdByRole": "string",
      "createdFrom": "string",
      "id": "string",
      "workflowRun": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `createdByAccount` | string |  |
| `createdByEndUser` | object |  |
| `createdByRole` | string |  |
| `createdFrom` | string |  |
| `id` | string |  |
| `workflowRun` | object |  |

## Native endpoint

Through the native Dify API, this operation is `GET /workflows/logs` (base URL `https://api.dify.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflow-logs.md) for the provider-specific parameters and requirements.

