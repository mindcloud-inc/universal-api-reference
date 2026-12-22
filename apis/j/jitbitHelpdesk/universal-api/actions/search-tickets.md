# Jitbit Helpdesk: Search Tickets



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/search-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/search-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/search-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search text for Jitbit ticket search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedToUserId": 1,
      "category": "string",
      "categoryId": 1,
      "issueDate": "string",
      "issueId": 1,
      "lastUpdated": "string",
      "priority": 1,
      "status": "string",
      "statusId": 1,
      "subject": "ava@example.com",
      "userId": 1,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedToUserId` | number | Assigned technician user ID. |
| `category` | string | Category name. |
| `categoryId` | number | Category ID. |
| `issueDate` | string | Ticket creation timestamp. |
| `issueId` | number | Ticket issue ID. |
| `lastUpdated` | string | Last update timestamp. |
| `priority` | number | Ticket priority. |
| `status` | string | Ticket status label. |
| `statusId` | number | Ticket status ID. |
| `subject` | string | Ticket subject. |
| `userId` | number | Requester user ID. |
| `userName` | string | Requester username. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /Search` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-tickets.md) for the provider-specific parameters and requirements.

