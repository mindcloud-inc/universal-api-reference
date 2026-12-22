# ChartMogul: List Opportunities

Retrieves opportunities from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-opportunities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-opportunities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-opportunities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "amountInCents": 1,
      "currency": "string",
      "customerUuid": "string",
      "estimatedCloseDate": "2026-05-07T12:00:00.000Z",
      "forecastCategory": "string",
      "owner": "string",
      "pipeline": "string",
      "pipelineStage": "string",
      "type": "string",
      "uuid": "string",
      "winLikelihood": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountInCents` | number |  |
| `currency` | string |  |
| `customerUuid` | string |  |
| `estimatedCloseDate` | date |  |
| `forecastCategory` | string |  |
| `owner` | string |  |
| `pipeline` | string |  |
| `pipelineStage` | string |  |
| `type` | string |  |
| `uuid` | string |  |
| `winLikelihood` | number |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /opportunities` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-opportunities.md) for the provider-specific parameters and requirements.

