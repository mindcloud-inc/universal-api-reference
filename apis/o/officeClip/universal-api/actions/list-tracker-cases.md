# OfficeClip: List Tracker Cases

Retrieves tracker cases from OfficeClip.

```
POST https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-tracker-cases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OfficeClip `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-tracker-cases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "binderSid": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeClip/actions/list-tracker-cases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "binderSid": "string"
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
| `binderSid` | string | yes | Required OfficeClip tracker binder id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "assignedTo": "string",
          "caseId": "string",
          "createdDate": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "name": "Ava Chen",
          "status": "string"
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
| `data[].assignedTo` | string |  |
| `data[].caseId` | string |  |
| `data[].createdDate` | date |  |
| `data[].id` | string |  |
| `data[].name` | string |  |
| `data[].status` | string |  |
| `pagination.first` | string |  |
| `pagination.last` | string |  |
| `pagination.next` | string |  |
| `pagination.prev` | string |  |
| `pagination.total` | number |  |

## Native endpoint

Through the native OfficeClip API, this operation is `GET /api/tracker-case-summary` (base URL `https://app.officeclip.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tracker-cases.md) for the provider-specific parameters and requirements.

