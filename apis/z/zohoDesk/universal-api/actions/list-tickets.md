# Zoho Desk: List Tickets

List Tickets with optional filters

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Desk `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-tickets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-tickets/run', {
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
| `status` | string | no | Filter by resolution status of the ticket. You can specify multiple status values here. Accepts multiple values as an array. |
| `channel` | list<string> | no | Filter by Channel through which the tickets originated. You can specify multiple channels. Accepts multiple values as an array. |
| `priority` | string | no | Filter tickets by Priority. Accepts multiple values as an array. |
| `receivedInDays` | list<number> | no | Fetches recent tickets based on `Customer Response Time`. One of: `15`, `30`, `90`. |
| `assignee` | list<string> | no | Filter tickets by assignee. Allowed Values: - `Unassiged` - 1 or more valid `assigneeIds` One of: `Unassigned`. Accepts multiple values as an array. |
| `departmentIds` | list<string> | no | Select the department(s) from which the tickets need to be queried. Accepts multiple values in one string, delimited by `,`. |
| `teamIds` | string | no | Filter Tickets by Teams. Allowed Values: - `Unassigned` - 1 or more valid `teamId` Accepts multiple values as an array. |
| `viewIds` | number | no | ID of the View to apply while fetching the resources. |
| `include` | list<string> | no | Specify any additional information you'd like to retrieve related to the tickets. One of: `assignee`, `contacts`, `departments`, `isRead`, `products`, `team`. Accepts multiple values as an array. |
| `fields` | string | no | Specify fields in your portal that you want to retrieve. (both pre-defined and custom fields are allowed) Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "channel": "string",
      "contactId": "string",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "departmentId": "string",
      "id": "string",
      "isArchived": true,
      "isSpam": true,
      "modifiedTime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "statusType": "string",
      "subject": "string",
      "ticketNumber": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `channel` | string |  |
| `contactId` | string |  |
| `createdTime` | date |  |
| `departmentId` | string |  |
| `id` | string |  |
| `isArchived` | boolean |  |
| `isSpam` | boolean |  |
| `modifiedTime` | date |  |
| `status` | string |  |
| `statusType` | string |  |
| `subject` | string |  |
| `ticketNumber` | string |  |
| `webUrl` | string |  |

## Native endpoint

Through the native Zoho Desk API, this operation is `GET /tickets` (base URL `https://desk.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tickets.md) for the provider-specific parameters and requirements.

