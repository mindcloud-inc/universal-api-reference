# ChartMogul: Retrieve Average Revenue Per Account (ARPA)

Retrieves ARPA from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/retrieve-average-revenue-per-account-arpa/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/retrieve-average-revenue-per-account-arpa/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "2026-03-01",
    "startDate": "2026-01-01"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/retrieve-average-revenue-per-account-arpa/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "2026-03-01",
      "startDate": "2026-01-01"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | yes | The end date for the metrics range in YYYY-MM-DD format. Example: `2026-03-01`. |
| `interval` | string | no | The reporting interval. Use values like day, week, month, quarter, or year. |
| `startDate` | string | yes | The start date for the metrics range in YYYY-MM-DD format. Example: `2026-01-01`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arpa": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "percentageChange": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arpa` | number |  |
| `date` | date |  |
| `percentageChange` | number |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /metrics/arpa` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-average-revenue-per-account-arpa.md) for the provider-specific parameters and requirements.

