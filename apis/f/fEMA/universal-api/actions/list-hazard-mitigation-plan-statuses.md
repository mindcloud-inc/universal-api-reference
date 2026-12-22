# FEMA: List Hazard Mitigation Plan Statuses

Retrieves hazard mitigation plan statuses from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hazard-mitigation-plan-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hazard-mitigation-plan-statuses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-hazard-mitigation-plan-statuses/run', {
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
      "apaDate": "2026-05-07T12:00:00.000Z",
      "communityIdNumber": "string",
      "countyName": "Ava Chen",
      "femaRegion": 1,
      "id": "string",
      "jurisdictionType": "string",
      "placeName": "Ava Chen",
      "planApprovalDate": "2026-05-07T12:00:00.000Z",
      "planExpirationDate": "2026-05-07T12:00:00.000Z",
      "planStatus": "string",
      "planTitle": "string",
      "planType": "string",
      "population": 1,
      "state": "string",
      "stateAbbreviation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apaDate` | date |  |
| `communityIdNumber` | string |  |
| `countyName` | string |  |
| `femaRegion` | number |  |
| `id` | string |  |
| `jurisdictionType` | string |  |
| `placeName` | string |  |
| `planApprovalDate` | date |  |
| `planExpirationDate` | date |  |
| `planStatus` | string |  |
| `planTitle` | string |  |
| `planType` | string |  |
| `population` | number |  |
| `state` | string |  |
| `stateAbbreviation` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/HazardMitigationPlanStatuses` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-hazard-mitigation-plan-statuses.md) for the provider-specific parameters and requirements.

