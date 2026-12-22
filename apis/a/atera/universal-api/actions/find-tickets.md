# Atera: Find tickets

Finds tickets in Atera.

```
POST https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atera `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-tickets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-tickets/run', {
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
| `customerId` | number | no | Filter tickets by customer ID. Example: `12345`. |
| `ticketStatus` | string | no | Filter tickets by ticket status. Example: `Open`. |
| `includeRelations` | boolean | no | Include ticket relation information. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CustomerID": 1,
      "CustomerName": "Ava Chen",
      "EndUserEmail": "ava@example.com",
      "EndUserFirstName": "Ava",
      "EndUserID": 1,
      "EndUserLastName": "Chen",
      "EndUserPhone": "string",
      "FirstComment": "string",
      "LastEndUserComment": "string",
      "LastEndUserCommentTimestamp": "string",
      "LastTechnicianComment": "string",
      "LastTechnicianCommentTimestamp": "string",
      "OffSiteDurationMinutes": 1,
      "OffSiteDurationSeconds": 1,
      "OffSLADurationMinutes": 1,
      "OnSiteDurationMinutes": 1,
      "OnSiteDurationSeconds": 1,
      "OnSLADurationMinutes": 1,
      "RelationType": "string",
      "TechnicianContactID": 1,
      "TechnicianEmail": "ava@example.com",
      "TechnicianFirstCommentDate": "string",
      "TechnicianFullName": "Ava Chen",
      "TicketCreatedDate": "string",
      "TicketID": 1,
      "TicketImpact": "string",
      "TicketNumber": "string",
      "TicketPriority": "string",
      "TicketSource": "string",
      "TicketStatus": "string",
      "TicketTitle": "string",
      "TicketType": "string",
      "TotalDurationMinutes": 1,
      "TotalDurationSeconds": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CustomerID` | number |  |
| `CustomerName` | string |  |
| `EndUserEmail` | string |  |
| `EndUserFirstName` | string |  |
| `EndUserID` | number |  |
| `EndUserLastName` | string |  |
| `EndUserPhone` | string |  |
| `FirstComment` | string |  |
| `LastEndUserComment` | string |  |
| `LastEndUserCommentTimestamp` | string |  |
| `LastTechnicianComment` | string |  |
| `LastTechnicianCommentTimestamp` | string |  |
| `OffSiteDurationMinutes` | number |  |
| `OffSiteDurationSeconds` | number |  |
| `OffSLADurationMinutes` | number |  |
| `OnSiteDurationMinutes` | number |  |
| `OnSiteDurationSeconds` | number |  |
| `OnSLADurationMinutes` | number |  |
| `RelationType` | string |  |
| `TechnicianContactID` | number |  |
| `TechnicianEmail` | string |  |
| `TechnicianFirstCommentDate` | string |  |
| `TechnicianFullName` | string |  |
| `TicketCreatedDate` | string |  |
| `TicketID` | number |  |
| `TicketImpact` | string |  |
| `TicketNumber` | string |  |
| `TicketPriority` | string |  |
| `TicketSource` | string |  |
| `TicketStatus` | string |  |
| `TicketTitle` | string |  |
| `TicketType` | string |  |
| `TotalDurationMinutes` | number |  |
| `TotalDurationSeconds` | number |  |

## Native endpoint

Through the native Atera API, this operation is `GET /api/v3/tickets` (base URL `https://app.atera.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-tickets.md) for the provider-specific parameters and requirements.

