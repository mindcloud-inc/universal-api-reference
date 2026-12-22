# Deep Infra: Query Inference Logs



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/query-inference-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/query-inference-logs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/query-inference-logs/run', {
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
| `deployId` | string | yes | Deployment ID whose inference logs should be queried. Example: `DpM4BkrjEspUwmTa`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completion_tokens": 1,
      "cost": 1,
      "created_at": "string",
      "deploy_id": "string",
      "model": "string",
      "prompt_tokens": 1,
      "request_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completion_tokens` | number | Output token count when returned. |
| `cost` | number | Estimated request cost when returned. |
| `created_at` | string | Log creation timestamp. |
| `deploy_id` | string | Deployment identifier for the log row. |
| `model` | string | Model used for the inference request. |
| `prompt_tokens` | number | Input token count when returned. |
| `request_id` | string | Inference request identifier. |
| `status` | string | Inference request status. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/logs/query` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-inference-logs.md) for the provider-specific parameters and requirements.

