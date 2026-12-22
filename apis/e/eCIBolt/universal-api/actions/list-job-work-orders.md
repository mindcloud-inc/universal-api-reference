# ECI Bolt: List Job Work Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-job-work-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECI Bolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-job-work-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-job-work-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Id of the job. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `refreshToken` | string | no | Token used to get the changed work orders, returned on the last page of the work orders. You should only send the refresh_token or the next_batch. |
| `refresh` | string | no | Return only directly changed records when value is "self" |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointmentEndTime": "string",
      "appointmentStartTime": "string",
      "completedDate": "string",
      "createdAt": "string",
      "crewIds": [
        1
      ],
      "crewNtoes": "string",
      "crewPayExtraAddedPay": 1,
      "crews": [
        "string"
      ],
      "departmentType": "string",
      "estimatedCompletionDate": "string",
      "etag": "string",
      "floorplanContractCharge": 1,
      "floorplanLaborCharge": 1,
      "floorplanOptionsCharges": [
        "string"
      ],
      "homeOwner": "string",
      "homeOwnerEmail": "ava@example.com",
      "homeOwnerPhone": "string",
      "id": 1,
      "jobExtrasCharges": [
        "string"
      ],
      "jobNumber": 1,
      "laborTotal": 1,
      "notes": "string",
      "percentageOfCompletion": 1,
      "priceTotal": 1,
      "rescheduleDate": "string",
      "scheduleChangeComment": "string",
      "scheduleChangeReason": "string",
      "stage": "string",
      "supervisorId": 1,
      "updatedAt": "string",
      "warrantyIssue": "string",
      "warrantyIssueId": 1,
      "workOrderType": "string",
      "workOrderTypeId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointmentEndTime` | string |  |
| `appointmentStartTime` | string |  |
| `completedDate` | string |  |
| `createdAt` | string |  |
| `crewIds` | array<number> |  |
| `crewNtoes` | string |  |
| `crewPayExtraAddedPay` | number |  |
| `crews` | array |  |
| `departmentType` | string |  |
| `estimatedCompletionDate` | string |  |
| `etag` | string |  |
| `floorplanContractCharge` | number |  |
| `floorplanLaborCharge` | number |  |
| `floorplanOptionsCharges` | array |  |
| `homeOwner` | string |  |
| `homeOwnerEmail` | string |  |
| `homeOwnerPhone` | string |  |
| `id` | number |  |
| `jobExtrasCharges` | array |  |
| `jobNumber` | number |  |
| `laborTotal` | number |  |
| `notes` | string |  |
| `percentageOfCompletion` | number |  |
| `priceTotal` | number |  |
| `rescheduleDate` | string |  |
| `scheduleChangeComment` | string |  |
| `scheduleChangeReason` | string |  |
| `stage` | string |  |
| `supervisorId` | number |  |
| `updatedAt` | string |  |
| `warrantyIssue` | string |  |
| `warrantyIssueId` | number |  |
| `workOrderType` | string |  |
| `workOrderTypeId` | number |  |

## Native endpoint

Through the native ECI Bolt API, this operation is `GET /open/v1/jobs/:id/work_orders` (base URL `https://app.bolttech.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-job-work-orders.md) for the provider-specific parameters and requirements.

