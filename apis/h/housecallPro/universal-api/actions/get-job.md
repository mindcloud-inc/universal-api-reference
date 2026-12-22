# Housecall Pro: Get Job



```
POST https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/get-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Housecall Pro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/get-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/housecallPro/actions/get-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the job. |
| `expand` | list | no | Fields to expand in the response body. One of: `appointments`, `attachments`. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "assignedEmployees": [
        {}
      ],
      "canceledAt": "2026-05-07T12:00:00.000Z",
      "companyId": "string",
      "companyName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customer": {},
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "invoiceNumber": "string",
      "jobFields": {},
      "leadSource": "string",
      "lockedAt": "2026-05-07T12:00:00.000Z",
      "notes": [
        {}
      ],
      "originalEstimateId": "string",
      "originalEstimateUuids": [
        "string"
      ],
      "outstandingBalance": 1,
      "recurrenceNumber": 1,
      "recurrenceRule": "string",
      "schedule": {},
      "subtotal": 1,
      "tags": [
        "string"
      ],
      "totalAmount": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workStatus": "string",
      "workTimestamps": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object | Job address details. |
| `assignedEmployees` | array<object> | Assigned employees. |
| `canceledAt` | date | Job cancellation timestamp. |
| `companyId` | string | Company ID. |
| `companyName` | string | Company name. |
| `createdAt` | date | Job creation timestamp. |
| `customer` | object | Customer attached to the job. |
| `deletedAt` | date | Job deletion timestamp. |
| `description` | string | Job description. |
| `id` | string | Job ID. |
| `invoiceNumber` | string | Invoice number. |
| `jobFields` | object | Job field values. |
| `leadSource` | string | Lead source. |
| `lockedAt` | date | Timestamp when the job was locked. |
| `notes` | array<object> | Job notes. |
| `originalEstimateId` | string | Original estimate ID. |
| `originalEstimateUuids` | array<string> | Original estimate UUIDs. |
| `outstandingBalance` | number | Outstanding balance. |
| `recurrenceNumber` | number | Recurrence instance number. |
| `recurrenceRule` | string | Recurrence rule. |
| `schedule` | object | Job schedule. |
| `subtotal` | number | Job subtotal. |
| `tags` | array<string> | Job tags. |
| `totalAmount` | number | Total job amount. |
| `updatedAt` | date | Job update timestamp. |
| `workStatus` | string | Work status. |
| `workTimestamps` | object | Job work timestamps. |

## Native endpoint

Through the native Housecall Pro API, this operation is `GET /jobs/:id` (base URL `https://api.housecallpro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job.md) for the provider-specific parameters and requirements.

