# FEMA: List FEMA Web Disaster Declarations

Retrieves FEMA web disaster declarations.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-web-disaster-declarations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-web-disaster-declarations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-fema-web-disaster-declarations/run', {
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
      "declarationDate": "2026-05-07T12:00:00.000Z",
      "declarationType": "string",
      "disasterName": "Ava Chen",
      "disasterNumber": 1,
      "disasterPageUrl": "https://example.com",
      "hash": "string",
      "hmProgramDeclared": true,
      "iaProgramDeclared": true,
      "id": "string",
      "ihProgramDeclared": true,
      "incidentBeginDate": "2026-05-07T12:00:00.000Z",
      "incidentEndDate": "2026-05-07T12:00:00.000Z",
      "incidentType": "string",
      "lastRefresh": "2026-05-07T12:00:00.000Z",
      "paProgramDeclared": true,
      "region": 1,
      "stateCode": "string",
      "stateName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `declarationDate` | date |  |
| `declarationType` | string |  |
| `disasterName` | string |  |
| `disasterNumber` | number |  |
| `disasterPageUrl` | string |  |
| `hash` | string |  |
| `hmProgramDeclared` | boolean |  |
| `iaProgramDeclared` | boolean |  |
| `id` | string |  |
| `ihProgramDeclared` | boolean |  |
| `incidentBeginDate` | date |  |
| `incidentEndDate` | date |  |
| `incidentType` | string |  |
| `lastRefresh` | date |  |
| `paProgramDeclared` | boolean |  |
| `region` | number |  |
| `stateCode` | string |  |
| `stateName` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/FemaWebDisasterDeclarations` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-fema-web-disaster-declarations.md) for the provider-specific parameters and requirements.

