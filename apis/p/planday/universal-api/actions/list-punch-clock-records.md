# Planday: List Punch Clock Records

Retrieves punch clock records from Planday.

```
POST https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-punch-clock-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planday `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-punch-clock-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planday/actions/list-punch-clock-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": "string"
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
| `employeeId` | number | no |  |
| `from` | string | yes |  |
| `limit` | number | no |  |
| `offset` | number | no |  |
| `shiftId` | number | no |  |
| `to` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endDateTime": "2026-05-07T12:00:00.000Z",
      "isApproved": true,
      "punchClockShiftId": 1,
      "shiftEndDateTime": "2026-05-07T12:00:00.000Z",
      "shiftId": 1,
      "shiftStartDateTime": "2026-05-07T12:00:00.000Z",
      "startDateTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDateTime` | date |  |
| `isApproved` | boolean |  |
| `punchClockShiftId` | number |  |
| `shiftEndDateTime` | date |  |
| `shiftId` | number |  |
| `shiftStartDateTime` | date |  |
| `startDateTime` | date |  |

## Native endpoint

Through the native Planday API, this operation is `GET /punchclock/v1.0/punchclockshifts` (base URL `https://openapi.planday.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-punch-clock-records.md) for the provider-specific parameters and requirements.

