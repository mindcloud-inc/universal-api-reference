# ECAL: List Batch Private Events By Subscriber And Reference Type

Retrieves batch private events by subscriber and reference type.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/list-batch-private-events-by-subscriber-and-reference-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECAL `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/list-batch-private-events-by-subscriber-and-reference-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ecalId": "string",
    "referenceType": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/list-batch-private-events-by-subscriber-and-reference-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ecalId": "string",
      "referenceType": "string"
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
| `ecalId` | string | yes | Subscriber ecal_id value for batch private event retrieval. |
| `referenceType` | string | yes | Reference type used with subscriber ecal_id for batch private event retrieval. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendarId": "string",
      "ecalId": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "reference": "string",
      "referenceType": "string",
      "startDate": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarId` | string |  |
| `ecalId` | string |  |
| `endDate` | date |  |
| `id` | string |  |
| `name` | string |  |
| `reference` | string |  |
| `referenceType` | string |  |
| `startDate` | date |  |
| `type` | string |  |

## Native endpoint

Through the native ECAL API, this operation is `GET /batch/events` (base URL `https://api.ecal.com/apiv2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-batch-private-events-by-subscriber-and-reference-type.md) for the provider-specific parameters and requirements.

