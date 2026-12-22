# Zoho People: Get Specific Attendance Entry

Retrieves an attendance entry from Zoho People.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-specific-attendance-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-specific-attendance-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-specific-attendance-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entryId` | string | yes | Attendance entry ID. |
| `date` | string | no | Required only when the origin day does not fall within the current year. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_by": "string",
      "created_time": "string",
      "employee": {
        "first_name": "Ava",
        "id": "string",
        "last_name": "Chen",
        "mail_id": "string",
        "zoho_id": "string"
      },
      "entry_id": "string",
      "is_break": true,
      "is_hourly_permission": true,
      "is_on_duty": true,
      "modified_by": "string",
      "modified_time": "string",
      "origin_day": "string",
      "punch_in": {
        "country": "string",
        "location": "string",
        "notes": "string",
        "punch": "string",
        "source": "string"
      },
      "punch_out": {
        "country": "string",
        "location": "string",
        "notes": "string",
        "punch": "string",
        "source": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_by` | string |  |
| `created_time` | string |  |
| `employee.first_name` | string |  |
| `employee.id` | string |  |
| `employee.last_name` | string |  |
| `employee.mail_id` | string |  |
| `employee.zoho_id` | string |  |
| `entry_id` | string |  |
| `is_break` | boolean |  |
| `is_hourly_permission` | boolean |  |
| `is_on_duty` | boolean |  |
| `modified_by` | string |  |
| `modified_time` | string |  |
| `origin_day` | string |  |
| `punch_in.country` | string |  |
| `punch_in.location` | string |  |
| `punch_in.notes` | string |  |
| `punch_in.punch` | string |  |
| `punch_in.source` | string |  |
| `punch_out.country` | string |  |
| `punch_out.location` | string |  |
| `punch_out.notes` | string |  |
| `punch_out.punch` | string |  |
| `punch_out.source` | string |  |

## Native endpoint

Through the native Zoho People API, this operation is `GET /api/v3/attendance/entries/:entryId` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-specific-attendance-entry.md) for the provider-specific parameters and requirements.

