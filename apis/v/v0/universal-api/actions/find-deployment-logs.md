# v0: Find Deployment Logs

Finds logs for a v0 deployment.

```
POST https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-deployment-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a v0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-deployment-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deploymentId": "dpl_abc123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/v0/actions/find-deployment-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deploymentId": "dpl_abc123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deploymentId` | string | yes | Use the canonical dpl_... deployment ID returned by Find Deployments, not the bare token from the inspector URL. Example: `dpl_abc123`. |
| `since` | number | no | Use the nextSince value returned by this action when paginating. Live verification showed the API expects a 13-digit millisecond timestamp in practice. Example: `1774287206570`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deploymentId": "string",
      "id": "string",
      "level": "string",
      "object": "string",
      "text": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `deploymentId` | string |  |
| `id` | string |  |
| `level` | string |  |
| `object` | string |  |
| `text` | string |  |
| `type` | string |  |

## Native endpoint

Through the native v0 API, this operation is `GET /v1/deployments/:deploymentId/logs` (base URL `https://api.v0.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-deployment-logs.md) for the provider-specific parameters and requirements.

