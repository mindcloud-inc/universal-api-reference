# Deskpro: List Ticket Filter Tickets

Retrieves tickets from a Deskpro ticket filter.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-ticket-filter-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deskpro `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-ticket-filter-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketFilterId": "1"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-ticket-filter-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketFilterId": "1"
    },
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
| `ticketFilterId` | number | yes | Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessCode": "string",
      "agent": 1,
      "agentTeam": 1,
      "auth": "string",
      "brand": 1,
      "countAgentReplies": 1,
      "countUserReplies": 1,
      "dateArchived": "2026-05-07T12:00:00.000Z",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateFirstAgentAssign": "2026-05-07T12:00:00.000Z",
      "dateFirstAgentReply": "2026-05-07T12:00:00.000Z",
      "dateLastAgentReply": "2026-05-07T12:00:00.000Z",
      "dateLastUserReply": "2026-05-07T12:00:00.000Z",
      "dateResolved": "2026-05-07T12:00:00.000Z",
      "dateStatus": "2026-05-07T12:00:00.000Z",
      "department": 1,
      "hasAttachments": true,
      "id": 1,
      "isHold": true,
      "organization": 1,
      "originalSubject": "string",
      "person": 1,
      "personEmail": "ava@example.com",
      "ref": "string",
      "status": "string",
      "subject": "string",
      "ticketStatus": "string",
      "urgency": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessCode` | string |  |
| `agent` | number |  |
| `agentTeam` | number |  |
| `auth` | string |  |
| `brand` | number |  |
| `countAgentReplies` | number |  |
| `countUserReplies` | number |  |
| `dateArchived` | date |  |
| `dateCreated` | date |  |
| `dateFirstAgentAssign` | date |  |
| `dateFirstAgentReply` | date |  |
| `dateLastAgentReply` | date |  |
| `dateLastUserReply` | date |  |
| `dateResolved` | date |  |
| `dateStatus` | date |  |
| `department` | number |  |
| `hasAttachments` | boolean |  |
| `id` | number |  |
| `isHold` | boolean |  |
| `organization` | number |  |
| `originalSubject` | string |  |
| `person` | number |  |
| `personEmail` | string |  |
| `ref` | string |  |
| `status` | string |  |
| `subject` | string |  |
| `ticketStatus` | string |  |
| `urgency` | number |  |

## Native endpoint

Through the native Deskpro API, this operation is `GET /ticket_filters/:ticketFilterId/tickets` (base URL `{{credentials.helpdeskUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-ticket-filter-tickets.md) for the provider-specific parameters and requirements.

