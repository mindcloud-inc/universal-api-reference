# Hamsa: Get Usage Statistics Chart

Retrieves usage statistics chart data from Hamsa.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-usage-statistics-chart/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-usage-statistics-chart/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startPeriod": "string",
    "endPeriod": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-usage-statistics-chart/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startPeriod": "string",
      "endPeriod": "string",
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
| `startPeriod` | string | yes |  |
| `endPeriod` | string | yes |  |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": [
        {
          "date": "2026-05-07T12:00:00.000Z",
          "unit": "string",
          "value": 1
        }
      ],
      "requests": [
        {
          "date": "2026-05-07T12:00:00.000Z",
          "unit": "string",
          "value": 1
        }
      ],
      "tokens": [
        {
          "date": "2026-05-07T12:00:00.000Z",
          "unit": "string",
          "value": 1
        }
      ],
      "transcription": [
        {
          "date": "2026-05-07T12:00:00.000Z",
          "unit": "string",
          "value": 1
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
| `cost[].date` | date |  |
| `cost[].unit` | string |  |
| `cost[].value` | number |  |
| `requests[].date` | date |  |
| `requests[].unit` | string |  |
| `requests[].value` | number |  |
| `tokens[].date` | date |  |
| `tokens[].unit` | string |  |
| `tokens[].value` | number |  |
| `transcription[].date` | date |  |
| `transcription[].unit` | string |  |
| `transcription[].value` | number |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v1/projects/statistics/chart` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage-statistics-chart.md) for the provider-specific parameters and requirements.

