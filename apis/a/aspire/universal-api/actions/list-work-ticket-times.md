# Aspire: List Work Ticket Times

Start and end time for a crew member during a visit for a work ticket.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-work-ticket-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-work-ticket-times/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-work-ticket-times/run', {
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
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptedDateTime": {},
      "acceptedUserID": {},
      "acceptedUserName": {},
      "approvedDateTime": {},
      "approvedUserID": {},
      "approvedUserName": {},
      "baseHourlyRate": 1,
      "baseLaborBurdenCost": 1,
      "baseLaborCost": 1,
      "branchID": {},
      "branchName": {},
      "branchTimeZone": {},
      "breakTime": {},
      "burdenedCost": 1,
      "contactID": 1,
      "contactName": "Ava Chen",
      "createdByUserID": 1,
      "createdByUserName": "Ava Chen",
      "createdDateTime": "string",
      "crewLeaderContactID": 1,
      "crewLeaderContactName": "Ava Chen",
      "distributedTime": true,
      "endTime": "string",
      "exportedDateTime": {},
      "exportedUserID": {},
      "exportedUserName": {},
      "gEOLocationEndLatitude": {},
      "gEOLocationEndLongitude": {},
      "gEOLocationStartLatitude": {},
      "gEOLocationStartLongitude": {},
      "hasBreakTime": {},
      "hours": 1,
      "invoiceID": {},
      "invoiceNumber": {},
      "lastModifiedByUserID": 1,
      "lastModifiedByUserName": "Ava Chen",
      "lastModifiedDateTime": "string",
      "opportunityServiceLaborRate": {},
      "opportunityServiceLaborRateID": {},
      "opportunityServiceLaborRateName": {},
      "oTHours": {},
      "oTLaborBurdenCost": 1,
      "oTLaborCost": 1,
      "payCodeID": {},
      "payCodeName": {},
      "routeID": {},
      "routeName": {},
      "startTime": "string",
      "warrantyTime": true,
      "workTicketID": {},
      "workTicketNumber": {},
      "workTicketTimeDate": "string",
      "workTicketTimeID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptedDateTime` | object |  |
| `acceptedUserID` | object |  |
| `acceptedUserName` | object |  |
| `approvedDateTime` | object |  |
| `approvedUserID` | object |  |
| `approvedUserName` | object |  |
| `baseHourlyRate` | number |  |
| `baseLaborBurdenCost` | number |  |
| `baseLaborCost` | number |  |
| `branchID` | object |  |
| `branchName` | object |  |
| `branchTimeZone` | object |  |
| `breakTime` | object |  |
| `burdenedCost` | number |  |
| `contactID` | number |  |
| `contactName` | string |  |
| `createdByUserID` | number |  |
| `createdByUserName` | string |  |
| `createdDateTime` | string |  |
| `crewLeaderContactID` | number |  |
| `crewLeaderContactName` | string |  |
| `distributedTime` | boolean |  |
| `endTime` | string |  |
| `exportedDateTime` | object |  |
| `exportedUserID` | object |  |
| `exportedUserName` | object |  |
| `gEOLocationEndLatitude` | object |  |
| `gEOLocationEndLongitude` | object |  |
| `gEOLocationStartLatitude` | object |  |
| `gEOLocationStartLongitude` | object |  |
| `hasBreakTime` | object |  |
| `hours` | number |  |
| `invoiceID` | object |  |
| `invoiceNumber` | object |  |
| `lastModifiedByUserID` | number |  |
| `lastModifiedByUserName` | string |  |
| `lastModifiedDateTime` | string |  |
| `opportunityServiceLaborRate` | object |  |
| `opportunityServiceLaborRateID` | object |  |
| `opportunityServiceLaborRateName` | object |  |
| `oTHours` | object |  |
| `oTLaborBurdenCost` | number |  |
| `oTLaborCost` | number |  |
| `payCodeID` | object |  |
| `payCodeName` | object |  |
| `routeID` | object |  |
| `routeName` | object |  |
| `startTime` | string |  |
| `warrantyTime` | boolean |  |
| `workTicketID` | object |  |
| `workTicketNumber` | object |  |
| `workTicketTimeDate` | string |  |
| `workTicketTimeID` | number |  |

## Native endpoint

Through the native Aspire API, this operation is `GET WorkTicketTimes` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-work-ticket-times.md) for the provider-specific parameters and requirements.

