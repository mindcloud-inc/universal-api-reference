# ServiceTitan: Get Jobs



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/job-planning-get-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/job-planning-get-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/job-planning-get-jobs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookingId` | number | no | Filters by booking ID that resulted in this job |
| `projectId` | number | no | Filters by project ID |
| `locationId` | number | no | Filters by job's location ID |
| `customerId` | number | no | Filters by job's customer ID |
| `ids` | string | no |  |
| `number` | string | no |  |
| `firstAppointmentStartsOnOrAfter` | string | no |  |
| `firstAppointmentStartsBefore` | string | no |  |
| `appointmentStartsOnOrAfter` | string | no |  |
| `appointmentStartsBefore` | string | no |  |
| `createdBefore` | string | no |  |
| `createdOnOrAfter` | string | no |  |
| `modifiedBefore` | string | no |  |
| `modifiedOnOrAfter` | string | no |  |
| `completedOnOrAfter` | string | no |  |
| `completedBefore` | string | no |  |
| `sort` | string | no |  |
| `externalDataApplicationGuid` | string | no |  |
| `externalDataKey` | string | no |  |
| `externalDataValues` | string | no |  |
| `jobStatus` | list<string> | no | Filters by job status Values: [Scheduled, Dispatched, InProgress, Hold, Completed, Canceled] One of: `Canceled`, `Completed`, `Dispatched`, `Hold`, `InProgress`, `Scheduled`. |
| `appointmentStatus` | string | no |  |
| `priority` | string | no |  |
| `technicianId` | number | no |  |
| `soldById` | number | no |  |
| `jobTypeId` | number | no |  |
| `campaignId` | number | no |  |
| `businessUnitId` | number | no |  |
| `invoiceId` | number | no |  |
| `tagTypeIds` | string | no |  |
| `hasUnusedAppointments` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointmentCount": 1,
      "bookingId": 1,
      "businessUnitId": 1,
      "campaignId": 1,
      "completedOn": "string",
      "createdById": 1,
      "createdFromEstimateId": 1,
      "createdOn": "string",
      "customerId": 1,
      "customerPo": "string",
      "customFields": [
        {}
      ],
      "equipmentIds": [
        1
      ],
      "estimateIds": [
        1
      ],
      "externalData": {},
      "firstAppointmentId": 1,
      "id": 1,
      "invoiceId": 1,
      "isAutoDispatched": true,
      "jobGeneratedLeadSource": {},
      "jobNumber": "string",
      "jobStatus": "string",
      "jobTypeId": 1,
      "lastAppointmentId": 1,
      "leadCallId": 1,
      "locationId": 1,
      "membershipId": 1,
      "modifiedOn": "string",
      "noCharge": true,
      "notificationsEnabled": true,
      "partnerLeadCallId": 1,
      "priority": "string",
      "projectId": 1,
      "recallForId": 1,
      "soldById": 1,
      "summary": "string",
      "summaryOfWork": "string",
      "tagTypeIds": [
        1
      ],
      "total": 1,
      "warrantyId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointmentCount` | number |  |
| `bookingId` | number |  |
| `businessUnitId` | number |  |
| `campaignId` | number |  |
| `completedOn` | string |  |
| `createdById` | number |  |
| `createdFromEstimateId` | number |  |
| `createdOn` | string |  |
| `customerId` | number |  |
| `customerPo` | string |  |
| `customFields` | array<object> |  |
| `equipmentIds` | array<number> |  |
| `estimateIds` | array<number> |  |
| `externalData` | object |  |
| `firstAppointmentId` | number |  |
| `id` | number |  |
| `invoiceId` | number |  |
| `isAutoDispatched` | boolean |  |
| `jobGeneratedLeadSource` | object |  |
| `jobNumber` | string |  |
| `jobStatus` | string |  |
| `jobTypeId` | number |  |
| `lastAppointmentId` | number |  |
| `leadCallId` | number |  |
| `locationId` | number |  |
| `membershipId` | number |  |
| `modifiedOn` | string |  |
| `noCharge` | boolean |  |
| `notificationsEnabled` | boolean |  |
| `partnerLeadCallId` | number |  |
| `priority` | string |  |
| `projectId` | number |  |
| `recallForId` | number |  |
| `soldById` | number |  |
| `summary` | string |  |
| `summaryOfWork` | string |  |
| `tagTypeIds` | array<number> |  |
| `total` | number |  |
| `warrantyId` | number |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET https://api.servicetitan.io/jpm/v2/tenant/{{credentials.tenant}}/jobs` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/job-planning-get-jobs.md) for the provider-specific parameters and requirements.

