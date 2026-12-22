# Classe365: Get Attendance by Date (Linear View)

Retrieves attendance data in linear view from Classe365.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-attendance-by-date-linear-view/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-attendance-by-date-linear-view/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-attendance-by-date-linear-view/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `acds_id` | string | no | Academic session id. |
| `date` | string | no | Attendance date in YYYY-MM-DD. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "studentId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `date` | date |  |
| `status` | string |  |
| `studentId` | number |  |

## Native endpoint

Through the native Classe365 API, this operation is `GET /rest/attendanceByDateInLV` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-attendance-by-date-linear-view.md) for the provider-specific parameters and requirements.

