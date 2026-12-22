# FEMA: List NFIP Community Layer Comprehensive

Retrieves NFIP community layer records from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-community-layer-comprehensive/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-community-layer-comprehensive/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-community-layer-comprehensive/run', {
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
      "alternateName": "Ava Chen",
      "censusGeoid": "string",
      "censusHousingUnitsEntire": 1,
      "censusPopulationEntire": 1,
      "censusYear": 1,
      "communityIdNumber": "string",
      "communityName": "Ava Chen",
      "communityNameShort": "Ava Chen",
      "county": "string",
      "countyCode": "string",
      "id": 1,
      "landAreaEntire": 1,
      "layerTypeCode": "string",
      "stateCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alternateName` | string |  |
| `censusGeoid` | string |  |
| `censusHousingUnitsEntire` | number |  |
| `censusPopulationEntire` | number |  |
| `censusYear` | number |  |
| `communityIdNumber` | string |  |
| `communityName` | string |  |
| `communityNameShort` | string |  |
| `county` | string |  |
| `countyCode` | string |  |
| `id` | number |  |
| `landAreaEntire` | number |  |
| `layerTypeCode` | string |  |
| `stateCode` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/NfipCommunityLayerComprehensive` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-nfip-community-layer-comprehensive.md) for the provider-specific parameters and requirements.

