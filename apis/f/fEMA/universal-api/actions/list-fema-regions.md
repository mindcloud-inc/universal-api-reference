# FEMA: List FEMA Regions

Retrieves FEMA regions.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-regions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-regions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-regions/run', {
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
      "address": "string",
      "city": "string",
      "hash": "string",
      "id": "string",
      "lastRefresh": "2026-05-07T12:00:00.000Z",
      "loc": {},
      "name": "Ava Chen",
      "region": 1,
      "regionGeometry": {},
      "state": "string",
      "states": [
        "string"
      ],
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `city` | string |  |
| `hash` | string |  |
| `id` | string |  |
| `lastRefresh` | date |  |
| `loc` | object |  |
| `name` | string |  |
| `region` | number |  |
| `regionGeometry` | object |  |
| `state` | string |  |
| `states` | array<string> |  |
| `zipCode` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v2/FemaRegions` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-fema-regions.md) for the provider-specific parameters and requirements.

