# Aspire: List Activities



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-activities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-activities/run', {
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
      "activityCategoryID": {},
      "activityCategoryName": {},
      "activityID": 1,
      "activityNumber": {},
      "activityType": "string",
      "completeDate": {},
      "completedByUserID": {},
      "completedByUserName": {},
      "createdByUserID": {},
      "createdByUserName": {},
      "createdDate": "string",
      "dueDate": {},
      "endDate": {},
      "includeClient": true,
      "includeCrew": true,
      "invoiceID": {},
      "isMileStone": true,
      "location": {},
      "modifiedDate": "string",
      "notes": "string",
      "opportunityID": {},
      "paymentID": {},
      "priority": {},
      "private": true,
      "propertyID": {},
      "sentDate": "string",
      "startDate": {},
      "status": {},
      "subject": "string",
      "workTicketID": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityCategoryID` | object |  |
| `activityCategoryName` | object |  |
| `activityID` | number |  |
| `activityNumber` | object |  |
| `activityType` | string |  |
| `completeDate` | object |  |
| `completedByUserID` | object |  |
| `completedByUserName` | object |  |
| `createdByUserID` | object |  |
| `createdByUserName` | object |  |
| `createdDate` | string |  |
| `dueDate` | object |  |
| `endDate` | object |  |
| `includeClient` | boolean |  |
| `includeCrew` | boolean |  |
| `invoiceID` | object |  |
| `isMileStone` | boolean |  |
| `location` | object |  |
| `modifiedDate` | string |  |
| `notes` | string |  |
| `opportunityID` | object |  |
| `paymentID` | object |  |
| `priority` | object |  |
| `private` | boolean |  |
| `propertyID` | object |  |
| `sentDate` | string |  |
| `startDate` | object |  |
| `status` | object |  |
| `subject` | string |  |
| `workTicketID` | object |  |

## Native endpoint

Through the native Aspire API, this operation is `GET Activities` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-activities.md) for the provider-specific parameters and requirements.

