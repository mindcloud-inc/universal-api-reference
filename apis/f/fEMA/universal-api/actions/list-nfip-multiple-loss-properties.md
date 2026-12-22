# FEMA: List NFIP Multiple Loss Properties

Retrieves NFIP multiple loss properties from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-multiple-loss-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-multiple-loss-properties/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-multiple-loss-properties/run', {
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
      "asOfDate": "2026-05-07T12:00:00.000Z",
      "censusBlockGroup": "string",
      "communityIdNumber": "string",
      "communityName": "Ava Chen",
      "county": "string",
      "fipsCountyCode": "string",
      "floodZone": "string",
      "fmaRl": true,
      "fmaSrl": true,
      "id": "string",
      "latitude": 1,
      "longitude": 1,
      "mostRecentDateofLoss": "2026-05-07T12:00:00.000Z",
      "nfipRl": true,
      "nfipSrl": true,
      "reportedCity": "string",
      "state": "string",
      "stateAbbreviation": "string",
      "totalLosses": 1,
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asOfDate` | date |  |
| `censusBlockGroup` | string |  |
| `communityIdNumber` | string |  |
| `communityName` | string |  |
| `county` | string |  |
| `fipsCountyCode` | string |  |
| `floodZone` | string |  |
| `fmaRl` | boolean |  |
| `fmaSrl` | boolean |  |
| `id` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `mostRecentDateofLoss` | date |  |
| `nfipRl` | boolean |  |
| `nfipSrl` | boolean |  |
| `reportedCity` | string |  |
| `state` | string |  |
| `stateAbbreviation` | string |  |
| `totalLosses` | number |  |
| `zipCode` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/NfipMultipleLossProperties` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-nfip-multiple-loss-properties.md) for the provider-specific parameters and requirements.

