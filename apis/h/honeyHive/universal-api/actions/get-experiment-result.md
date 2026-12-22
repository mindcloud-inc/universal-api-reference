# HoneyHive: Get Experiment Result

Retrieves an experiment result from HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-experiment-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-experiment-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runId": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-experiment-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runId": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `runId` | string | yes | Run ID. |
| `projectId` | string | yes | Project ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `aggregateFunction` | string | no | Aggregate function. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datapoints": [
        {}
      ],
      "failed": true,
      "metrics": {
        "aggregationFunction": "string",
        "details": {}
      },
      "passed": true,
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datapoints` | array<object> |  |
| `failed` | boolean |  |
| `metrics` | object |  |
| `metrics.aggregationFunction` | string |  |
| `metrics.details` | object |  |
| `passed` | boolean |  |
| `status` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native HoneyHive API, this operation is `GET /runs/{run_id}/result` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-experiment-result.md) for the provider-specific parameters and requirements.

