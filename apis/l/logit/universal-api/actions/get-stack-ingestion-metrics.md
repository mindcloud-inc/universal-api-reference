# Logit: Get Stack Ingestion Metrics

Retrieves stack ingestion metrics from Logit.

```
POST https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-ingestion-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-ingestion-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stackId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-ingestion-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stackId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stackId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "averagePerSecond": "string",
      "lastPerMinute": "string",
      "lastPerSecond": "string",
      "maxPerMinute": "string",
      "points": [
        {}
      ],
      "receivingData": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averagePerSecond` | string |  |
| `lastPerMinute` | string |  |
| `lastPerSecond` | string |  |
| `maxPerMinute` | string |  |
| `points` | array<object> |  |
| `receivingData` | boolean |  |

## Native endpoint

Through the native Logit API, this operation is `GET /api/stacks/:stackId/ingestion/metrics` (base URL `https://dashboard.logit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stack-ingestion-metrics.md) for the provider-specific parameters and requirements.

