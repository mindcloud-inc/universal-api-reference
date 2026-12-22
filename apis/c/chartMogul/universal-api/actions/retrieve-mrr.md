# ChartMogul: Retrieve MRR

Retrieves MRR from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/retrieve-mrr/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/retrieve-mrr/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/retrieve-mrr/run', {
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
      "date": "2026-05-07T12:00:00.000Z",
      "mrr": 1,
      "mrrChurn": 1,
      "mrrContraction": 1,
      "mrrExpansion": 1,
      "mrrNewBusiness": 1,
      "mrrReactivation": 1,
      "percentageChange": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date |  |
| `mrr` | number |  |
| `mrrChurn` | number |  |
| `mrrContraction` | number |  |
| `mrrExpansion` | number |  |
| `mrrNewBusiness` | number |  |
| `mrrReactivation` | number |  |
| `percentageChange` | number |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /metrics/mrr` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-mrr.md) for the provider-specific parameters and requirements.

