# MILKEE: Update Time Entry

Updates an existing time entry in MILKEE.

```
POST https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/update-time-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MILKEE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/update-time-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "4640",
    "timeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mILKEE/actions/update-time-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "4640",
      "timeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billable` | boolean | no | Whether the time is billable. |
| `companyId` | string | yes | The numeric MILKEE company ID used in the request path. Default: `4640`. |
| `date` | string | no | Date of work. |
| `description` | string | no | Description of work performed. |
| `end` | string | no | End time in H:i format. |
| `force` | boolean | no | Force update of invoiced entries. |
| `hourlyRate` | number | no | Hourly rate for the entry. |
| `hours` | number | no | Hours worked. |
| `invoiceId` | number | no | Associated invoice ID. |
| `minutes` | number | no | Minutes worked. |
| `projectId` | number | no | ID of the project. |
| `start` | string | no | Start time in H:i format. |
| `status` | string | no | Time entry status: open, invoiced, or paid. |
| `taskId` | number | no | Associated task ID. |
| `timeId` | string | yes | The numeric MILKEE time entry ID used in the request path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native MILKEE API, this operation is `PUT /companies/:companyId/times/:timeId` (base URL `https://app.milkee.ch/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-time-entry.md) for the provider-specific parameters and requirements.

