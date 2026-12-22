# Zoho People: Get Specific Leave Request

Retrieves a leave request from Zoho People.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-specific-leave-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-specific-leave-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-specific-leave-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | yes | Leave request record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approval_status": "string",
      "created_time": "string",
      "date_of_request": "string",
      "days": {},
      "employee": {
        "id": "string",
        "name": "Ava Chen",
        "zoho_id": 1
      },
      "from_date": "string",
      "leave_id": 1,
      "leave_type": {
        "id": 1,
        "name": "Ava Chen",
        "type": "string"
      },
      "modified_time": "string",
      "Reason": "string",
      "to_date": "string",
      "unit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approval_status` | string |  |
| `created_time` | string |  |
| `date_of_request` | string |  |
| `days` | object |  |
| `employee.id` | string |  |
| `employee.name` | string |  |
| `employee.zoho_id` | number |  |
| `from_date` | string |  |
| `leave_id` | number |  |
| `leave_type.id` | number |  |
| `leave_type.name` | string |  |
| `leave_type.type` | string |  |
| `modified_time` | string |  |
| `Reason` | string |  |
| `to_date` | string |  |
| `unit` | string |  |

## Native endpoint

Through the native Zoho People API, this operation is `GET /api/v3/leave-tracker/leaves/:recordId` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-specific-leave-request.md) for the provider-specific parameters and requirements.

