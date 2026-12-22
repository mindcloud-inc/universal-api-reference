# HR Partner: Get Leave Request



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-leave-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-leave-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leaveRequestID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-leave-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leaveRequestID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leaveRequestID` | string | yes | Leave request ID from HR Partner. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "absenceReason": "string",
      "attachments": [
        {}
      ],
      "description": "string",
      "duration": 1,
      "employee": {},
      "id": 1,
      "leaveApprovalCondition": "string",
      "leaveEndDate": "2026-05-07T12:00:00.000Z",
      "leaveRequestActions": [
        {}
      ],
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
| `attachments` | array<object> |  |
| `description` | string |  |
| `duration` | number |  |
| `employee` | object |  |
| `id` | number |  |
| `leaveApprovalCondition` | string |  |
| `leaveEndDate` | date |  |
| `leaveRequestActions` | array<object> |  |
| `leaveRequestType` | string |  |
| `leaveStartDate` | date |  |
| `notes` | string |  |
| `reason` | string |  |
| `status` | string |  |
| `units` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /leave_request/:leaverequestID` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-leave-request.md) for the provider-specific parameters and requirements.

