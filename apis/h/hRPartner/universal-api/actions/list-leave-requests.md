# HR Partner: List Leave Requests



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-leave-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-leave-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-leave-requests/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "absenceReason": "string",
      "description": "string",
      "duration": 1,
      "employee": {},
      "id": 1,
      "leaveEndDate": "2026-05-07T12:00:00.000Z",
      "leaveRequestType": "string",
      "leaveStartDate": "2026-05-07T12:00:00.000Z",
      "notes": "string",
      "reason": "string",
      "status": "string",
      "units": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `absenceReason` | string |  |
| `description` | string |  |
| `duration` | number |  |
| `employee` | object |  |
| `id` | number |  |
| `leaveEndDate` | date |  |
| `leaveRequestType` | string |  |
| `leaveStartDate` | date |  |
| `notes` | string |  |
| `reason` | string |  |
| `status` | string |  |
| `units` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /leave_requests` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leave-requests.md) for the provider-specific parameters and requirements.

