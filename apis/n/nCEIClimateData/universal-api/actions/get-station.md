# NCEI Climate Data: Get Station

Retrieves station details from NCEI Climate Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/nCEIClimateData/actions/get-station/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NCEI Climate Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nCEIClimateData/actions/get-station/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stationId": "COOP:010008"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nCEIClimateData/actions/get-station/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stationId": "COOP:010008"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stationId` | string | yes | Station identifier to retrieve, for example COOP:010008. Example: `COOP:010008`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datacoverage": 1,
      "elevation": 1,
      "elevationUnit": "string",
      "id": "string",
      "latitude": 1,
      "longitude": 1,
      "maxdate": "2026-05-07T12:00:00.000Z",
      "mindate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datacoverage` | number |  |
| `elevation` | number |  |
| `elevationUnit` | string |  |
| `id` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `maxdate` | date |  |
| `mindate` | date |  |
| `name` | string |  |

## Native endpoint

Through the native NCEI Climate Data API, this operation is `GET /stations/[:stationId]` (base URL `https://www.ncei.noaa.gov/cdo-web/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-station.md) for the provider-specific parameters and requirements.

