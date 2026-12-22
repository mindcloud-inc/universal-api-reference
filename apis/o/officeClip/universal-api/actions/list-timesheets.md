# OfficeClip: List Timesheets

Retrieves timesheets from OfficeClip.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-timesheets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeClip `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-timesheets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-timesheets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "string"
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
| `category` | string | yes | Required OfficeClip category such as inbox, outbox, or archived. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "createdByUserName": "Ava Chen",
          "employeeId": "string",
          "fromDate": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "mode": "string",
          "security": {
            "append": true,
            "delete": true,
            "read": true,
            "write": true
          },
          "stageId": 1,
          "status": "string",
          "toDate": "2026-05-07T12:00:00.000Z",
          "totalHours": 1
        }
      ],
      "pagination": {
        "first": "string",
        "last": "string",
        "next": "string",
        "prev": "string",
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].createdByUserName` | string |  |
| `data[].employeeId` | string |  |
| `data[].fromDate` | date |  |
| `data[].id` | string |  |
| `data[].mode` | string |  |
| `data[].security.append` | boolean |  |
| `data[].security.delete` | boolean |  |
| `data[].security.read` | boolean |  |
| `data[].security.write` | boolean |  |
| `data[].stageId` | number |  |
| `data[].status` | string |  |
| `data[].toDate` | date |  |
| `data[].totalHours` | number |  |
| `pagination.first` | string |  |
| `pagination.last` | string |  |
| `pagination.next` | string |  |
| `pagination.prev` | string |  |
| `pagination.total` | number |  |

## Native endpoint

Through the native OfficeClip API, this operation is `GET /api/timesheet-summary` (base URL `https://app.officeclip.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-timesheets.md) for the provider-specific parameters and requirements.

