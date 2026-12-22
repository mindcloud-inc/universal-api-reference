# ECI Bolt: Create Work Order



```
POST https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/create-work-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECI Bolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/create-work-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/create-work-order/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workOrder` | object | no |  |
| `workOrder.stageId` | number | no |  |
| `workOrder.workOrderTypeId` | number | no |  |
| `workOrder.rescheduleDate` | string | no |  |
| `workOrder.estimatedCompletionDate` | string | no |  |
| `workOrder.completedDate` | string | no |  |
| `workOrder.crewNotes` | string | no |  |
| `workOrder.notes` | string | no |  |
| `workOrder.jobId` | number | no |  |
| `workOrder.appointmentStartTime` | string | no |  |
| `workOrder.appointmentEndTime` | string | no |  |
| `workOrder.assignCrewIds[]` | array<number> | no | Accepts multiple values as an array. |
| `workOrder.scheduleChangeComment` | string | no |  |
| `workOrder.scheduleChangeReasonId` | number | no |  |
| `workOrder.skipScheduleRules` | boolean | no |  |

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

Through the native ECI Bolt API, this operation is `POST /open/v1/work_orders` (base URL `https://app.bolttech.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-work-order.md) for the provider-specific parameters and requirements.

