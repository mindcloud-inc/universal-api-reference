# FEMA: List Public Assistance Grant Award Activities

Retrieves public assistance grant award activities from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-public-assistance-grant-award-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-public-assistance-grant-award-activities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-public-assistance-grant-award-activities/run', {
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
      "applicantId": "string",
      "applicantName": "Ava Chen",
      "county": "string",
      "damageCategoryCode": "string",
      "dateObligated": "2026-05-07T12:00:00.000Z",
      "declarationDate": "2026-05-07T12:00:00.000Z",
      "declarationTitle": "string",
      "disasterNumber": 1,
      "disasterType": "string",
      "eligibilityStatus": "string",
      "federalShareObligated": 1,
      "fundingStatus": "string",
      "id": "string",
      "incidentType": "string",
      "paCloseoutStatus": "string",
      "pnpStatus": true,
      "projectTitle": "string",
      "pwNumber": 1,
      "region": 1,
      "sriaDisaster": true,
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
| `applicantId` | string |  |
| `applicantName` | string |  |
| `county` | string |  |
| `damageCategoryCode` | string |  |
| `dateObligated` | date |  |
| `declarationDate` | date |  |
| `declarationTitle` | string |  |
| `disasterNumber` | number |  |
| `disasterType` | string |  |
| `eligibilityStatus` | string |  |
| `federalShareObligated` | number |  |
| `fundingStatus` | string |  |
| `id` | string |  |
| `incidentType` | string |  |
| `paCloseoutStatus` | string |  |
| `pnpStatus` | boolean |  |
| `projectTitle` | string |  |
| `pwNumber` | number |  |
| `region` | number |  |
| `sriaDisaster` | boolean |  |
| `state` | string |  |
| `stateAbbreviation` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v2/PublicAssistanceGrantAwardActivities` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-public-assistance-grant-award-activities.md) for the provider-specific parameters and requirements.

