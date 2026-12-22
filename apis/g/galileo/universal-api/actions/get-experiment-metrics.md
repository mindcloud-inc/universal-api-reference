# Galileo: Get Experiment Metrics

Retrieves metrics for a Galileo experiment.

```
POST https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-experiment-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Galileo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-experiment-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experimentId": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/galileo/actions/get-experiment-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experimentId": "string",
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
| `experimentId` | string | yes | Galileo experiment UUID. |
| `projectId` | string | yes | Galileo project UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metrics": [
        {
          "average": 1,
          "buckets": {},
          "dataType": "string",
          "name": "Ava Chen",
          "rollUpMethod": "string"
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
| `metrics` | array<object> |  |
| `metrics[].average` | number |  |
| `metrics[].buckets` | object |  |
| `metrics[].dataType` | string |  |
| `metrics[].name` | string |  |
| `metrics[].rollUpMethod` | string |  |

## Native endpoint

Through the native Galileo API, this operation is `POST /v2/projects/:project_id/experiments/:experiment_id/metrics` (base URL `https://api.galileo.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-experiment-metrics.md) for the provider-specific parameters and requirements.

