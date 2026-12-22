# Cypress: Average Run Duration Over Time

Retrieves average run durations over time from Cypress Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cypress/actions/average-run-duration-over-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cypress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cypress/actions/average-run-duration-over-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cypress/actions/average-run-duration-over-time/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "avgPassRunDuration": 1,
      "day": "string",
      "maxPassRunDuration": 1,
      "mdnPassRunDuration": 1,
      "minPassRunDuration": 1,
      "projectName": "Ava Chen",
      "runCount": 1,
      "week": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgPassRunDuration` | number | Average passing run duration in milliseconds. |
| `day` | string | Day bucket returned by Cypress. |
| `maxPassRunDuration` | number | Maximum passing run duration in milliseconds. |
| `mdnPassRunDuration` | number | Median passing run duration in milliseconds. |
| `minPassRunDuration` | number | Minimum passing run duration in milliseconds. |
| `projectName` | string | Cypress project name returned by the report. |
| `runCount` | number | Number of runs counted in the period. |
| `week` | string | Week bucket returned by Cypress. |

## Native endpoint

Through the native Cypress API, this operation is `GET /` (base URL `https://cloud.cypress.io/enterprise-reporting/report`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/average-run-duration-over-time.md) for the provider-specific parameters and requirements.

