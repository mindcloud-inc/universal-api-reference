# Aspire: List Attachments



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-attachments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-attachments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-attachments/run', {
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
| `$filter` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activityID": {},
      "activityNumber": {},
      "attachmentID": 1,
      "attachmentName": "Ava Chen",
      "attachmentTypeID": 1,
      "attachmentTypeName": "Ava Chen",
      "attachToInvoice": true,
      "contactID": {},
      "contactName": {},
      "dateUploaded": "string",
      "employeeIncidentID": {},
      "equipmentDescription": {},
      "equipmentID": {},
      "exposeToCrew": true,
      "externalContentID": {},
      "fileExtension": "string",
      "gEOLocationLatitude": {},
      "gEOLocationLongitude": {},
      "note": {},
      "notificationTemplateID": {},
      "opportunityID": 1,
      "opportunityNumber": 1,
      "originalFileName": "Ava Chen",
      "propertyID": 1,
      "propertyName": "Ava Chen",
      "propertyQACategoryID": {},
      "receiptID": {},
      "receiptNumber": {},
      "showCustomer": {},
      "workTicketID": {},
      "workTicketNumber": {},
      "workTicketVisitID": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityID` | object |  |
| `activityNumber` | object |  |
| `attachmentID` | number |  |
| `attachmentName` | string |  |
| `attachmentTypeID` | number |  |
| `attachmentTypeName` | string |  |
| `attachToInvoice` | boolean |  |
| `contactID` | object |  |
| `contactName` | object |  |
| `dateUploaded` | string |  |
| `employeeIncidentID` | object |  |
| `equipmentDescription` | object |  |
| `equipmentID` | object |  |
| `exposeToCrew` | boolean |  |
| `externalContentID` | object |  |
| `fileExtension` | string |  |
| `gEOLocationLatitude` | object |  |
| `gEOLocationLongitude` | object |  |
| `note` | object |  |
| `notificationTemplateID` | object |  |
| `opportunityID` | number |  |
| `opportunityNumber` | number |  |
| `originalFileName` | string |  |
| `propertyID` | number |  |
| `propertyName` | string |  |
| `propertyQACategoryID` | object |  |
| `receiptID` | object |  |
| `receiptNumber` | object |  |
| `showCustomer` | object |  |
| `workTicketID` | object |  |
| `workTicketNumber` | object |  |
| `workTicketVisitID` | object |  |

## Native endpoint

Through the native Aspire API, this operation is `GET Attachments` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-attachments.md) for the provider-specific parameters and requirements.

