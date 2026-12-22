# FEMA: List FEMA Web Disaster Summaries

Retrieves FEMA web disaster summaries.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-web-disaster-summaries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-web-disaster-summaries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-web-disaster-summaries/run', {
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
      "disasterNumber": 1,
      "hash": "string",
      "iaLoadDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lastRefresh": "2026-05-07T12:00:00.000Z",
      "paLoadDate": "2026-05-07T12:00:00.000Z",
      "totalAmountHaApproved": 1,
      "totalAmountIhpApproved": 1,
      "totalAmountOnaApproved": 1,
      "totalNumberIaApproved": 1,
      "totalObligatedAmountCatAb": 1,
      "totalObligatedAmountCatC2g": 1,
      "totalObligatedAmountHmgp": 1,
      "totalObligatedAmountPa": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `disasterNumber` | number |  |
| `hash` | string |  |
| `iaLoadDate` | date |  |
| `id` | string |  |
| `lastRefresh` | date |  |
| `paLoadDate` | date |  |
| `totalAmountHaApproved` | number |  |
| `totalAmountIhpApproved` | number |  |
| `totalAmountOnaApproved` | number |  |
| `totalNumberIaApproved` | number |  |
| `totalObligatedAmountCatAb` | number |  |
| `totalObligatedAmountCatC2g` | number |  |
| `totalObligatedAmountHmgp` | number |  |
| `totalObligatedAmountPa` | number |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/FemaWebDisasterSummaries` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-fema-web-disaster-summaries.md) for the provider-specific parameters and requirements.

