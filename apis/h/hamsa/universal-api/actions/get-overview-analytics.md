# Hamsa: Get Overview Analytics

Retrieves voice agent overview analytics from Hamsa.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-overview-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-overview-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-overview-analytics/run', {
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
| `endPeriod` | string | no |  |
| `period` | string | no | Default: `TODAY`. |
| `startPeriod` | string | no |  |
| `timeDifference` | string | no | Default: `0`. |
| `voiceAgentId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "averageMessagesPerSession": 1,
      "averageSessionDuration": 1,
      "averageWordsPerAiResponse": 1,
      "callsByDurationBuckets": {
        "longDurationBucketCalls": 1,
        "mediumDurationBucketCalls": 1,
        "shortDurationBucketCalls": 1
      },
      "callsOverTime": [
        {
          "count": "string",
          "timeBucket": "string"
        }
      ],
      "forwardToHumanAgent": 1,
      "liveSessionsNumber": 1,
      "totalSessionDuration": 1,
      "totalSessionsNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averageMessagesPerSession` | number |  |
| `averageSessionDuration` | number |  |
| `averageWordsPerAiResponse` | number |  |
| `callsByDurationBuckets.longDurationBucketCalls` | number |  |
| `callsByDurationBuckets.mediumDurationBucketCalls` | number |  |
| `callsByDurationBuckets.shortDurationBucketCalls` | number |  |
| `callsOverTime[].count` | string |  |
| `callsOverTime[].timeBucket` | string |  |
| `forwardToHumanAgent` | number |  |
| `liveSessionsNumber` | number |  |
| `totalSessionDuration` | number |  |
| `totalSessionsNumber` | number |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v1/agent-analytics/overview` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-overview-analytics.md) for the provider-specific parameters and requirements.

