# GIRITON: List Attendance Requests

Retrieves a list of attendance requests from GIRITON.

```
POST https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-attendance-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GIRITON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-attendance-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-attendance-requests/run', {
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
| `requestStates` | string | no | Comma-separated request states such as new, approved, refused, deleted, or all. |
| `requestTypes` | string | no | Comma-separated request types such as attendance_new, attendance_change, shift, or all. |
| `dateFrom` | string | no | Start date of the request period. |
| `dateTo` | string | no | End date of the request period. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "entries": [
        {}
      ],
      "newestTimestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of attendance request entries returned. |
| `entries` | array<object> | Attendance request entries returned by GIRITON. |
| `newestTimestamp` | date | Newest timestamp reported by GIRITON for the request list. |

## Native endpoint

Through the native GIRITON API, this operation is `GET /requests/requests` (base URL `https://rest.giriton.com/system/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-attendance-requests.md) for the provider-specific parameters and requirements.

