# WaiverFile: List Waiver Data

Retrieves waiver data from WaiverFile.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waiver-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverFile `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waiver-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z",
    "includeCustomColumns": true,
    "consolidateParticipants": true,
    "pageIndex": 1,
    "pageSize": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waiver-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z",
      "includeCustomColumns": true,
      "consolidateParticipants": true,
      "pageIndex": 1,
      "pageSize": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | yes |  |
| `endDate` | date | yes |  |
| `includeCustomColumns` | boolean | yes |  |
| `consolidateParticipants` | boolean | yes |  |
| `pageIndex` | number | yes |  |
| `pageSize` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Table": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Table` | array<object> |  |

## Native endpoint

Through the native WaiverFile API, this operation is `GET /GetWaiverData` (base URL `https://api.waiverfile.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-waiver-data.md) for the provider-specific parameters and requirements.

