# Atera: Find ticket comments

Finds comments for a specific Atera ticket.

```
POST https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-ticket-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atera `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-ticket-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atera/actions/find-ticket-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": 1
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
| `ticketId` | number | yes | System ticket ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Comment": "string",
      "CommentHtml": "string",
      "Date": "string",
      "Email": "ava@example.com",
      "EndUserID": 1,
      "FirstName": "Ava",
      "IsInternal": true,
      "LastName": "Chen",
      "TechnicianContactID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Comment` | string |  |
| `CommentHtml` | string |  |
| `Date` | string |  |
| `Email` | string |  |
| `EndUserID` | number |  |
| `FirstName` | string |  |
| `IsInternal` | boolean |  |
| `LastName` | string |  |
| `TechnicianContactID` | number |  |

## Native endpoint

Through the native Atera API, this operation is `GET /api/v3/tickets/:ticketId/comments` (base URL `https://app.atera.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-ticket-comments.md) for the provider-specific parameters and requirements.

