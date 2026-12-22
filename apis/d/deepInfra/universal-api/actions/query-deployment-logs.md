# Deep Infra: Query Deployment Logs



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/query-deployment-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/query-deployment-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deployId": "DpM4BkrjEspUwmTa"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/query-deployment-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deployId": "DpM4BkrjEspUwmTa"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deployId` | string | yes | Deployment ID whose deployment logs should be queried. Example: `DpM4BkrjEspUwmTa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deploy_id": "string",
      "level": "string",
      "message": "string",
      "request_id": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deploy_id` | string | Deployment identifier. |
| `level` | string | Log level. |
| `message` | string | Log message. |
| `request_id` | string | Related request identifier when returned. |
| `timestamp` | string | Log timestamp. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/deployment_logs/query` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-deployment-logs.md) for the provider-specific parameters and requirements.

