# Request Tracker (RT): Comment on Ticket

Adds a comment to a ticket in Request Tracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/requestTrackerRT/actions/comment-on-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Request Tracker (RT) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/requestTrackerRT/actions/comment-on-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string",
    "contentType": "text/plain",
    "ticketId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/requestTrackerRT/actions/comment-on-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string",
      "contentType": "text/plain",
      "ticketId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Comment body to add to the ticket. |
| `contentType` | string | yes | Content type for the comment body. Default: `text/plain`. |
| `subject` | string | no | Optional subject for the comment. |
| `ticketId` | string | yes | The numeric RT ticket ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Request Tracker (RT) API returns.

## Native endpoint

Through the native Request Tracker (RT) API, this operation is `POST ticket/:ticketId/comment` (base URL `https://try.requesttracker.io/sufongepl_57381/REST/2.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/comment-on-ticket.md) for the provider-specific parameters and requirements.

