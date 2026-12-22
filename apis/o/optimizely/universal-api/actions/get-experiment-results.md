# Optimizely: Get Experiment Results

Retrieves results for an experiment in Optimizely.

```
POST https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-experiment-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optimizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-experiment-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experimentId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-experiment-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experimentId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `experimentId` | string | yes | The experiment id to fetch results for. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidenceThreshold": 1,
      "endTime": "string",
      "experimentId": 1,
      "isStale": true,
      "metrics": [
        {}
      ],
      "reach": 1,
      "startTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidenceThreshold` | number |  |
| `endTime` | string |  |
| `experimentId` | number |  |
| `isStale` | boolean |  |
| `metrics` | array<object> |  |
| `reach` | number |  |
| `startTime` | string |  |

## Native endpoint

Through the native Optimizely API, this operation is `GET /experiments/{experimentId}/results` (base URL `https://api.optimizely.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-experiment-results.md) for the provider-specific parameters and requirements.

