# FEMA: List OpenFEMA Data Set Fields

Retrieves OpenFEMA data set fields from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-openfema-data-set-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-openfema-data-set-fields/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-openfema-data-set-fields/run', {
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
      "datasetId": "string",
      "datasetVersion": 1,
      "description": "string",
      "hash": "string",
      "id": "string",
      "isNestedObject": true,
      "isNullable": true,
      "isSearchable": true,
      "lastRefresh": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "openFemaDataSet": "string",
      "primaryKey": true,
      "sortOrder": 1,
      "srid": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datasetId` | string |  |
| `datasetVersion` | number |  |
| `description` | string |  |
| `hash` | string |  |
| `id` | string |  |
| `isNestedObject` | boolean |  |
| `isNullable` | boolean |  |
| `isSearchable` | boolean |  |
| `lastRefresh` | date |  |
| `name` | string |  |
| `openFemaDataSet` | string |  |
| `primaryKey` | boolean |  |
| `sortOrder` | number |  |
| `srid` | string |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/DataSetFields` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-openfema-data-set-fields.md) for the provider-specific parameters and requirements.

