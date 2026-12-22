# Recreation.gov: List Rec Area Activities

Retrieves activities for a recreation area from Recreation.gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-rec-area-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recreation.gov `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-rec-area-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-rec-area-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
| `id` | number | yes |  |
| `query` | string | no | Filter activities by name. |
| `limit` | number | no | Maximum number of records to return. |
| `offset` | number | no | Number of records to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ActivityID": 1,
      "ActivityLevel": 1,
      "ActivityName": "Ava Chen",
      "ActivityParentID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ActivityID` | number |  |
| `ActivityLevel` | number |  |
| `ActivityName` | string |  |
| `ActivityParentID` | number |  |

## Native endpoint

Through the native Recreation.gov API, this operation is `GET /recareas/{id}/activities` (base URL `https://ridb.recreation.gov/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rec-area-activities.md) for the provider-specific parameters and requirements.

