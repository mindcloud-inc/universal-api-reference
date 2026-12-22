# GrooveHQ: Change Ticket Mailbox

Changes a ticket's mailbox in GrooveHQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/change-ticket-mailbox/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrooveHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/change-ticket-mailbox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": "1001",
    "mailboxId": "10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/change-ticket-mailbox/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": "1001",
      "mailboxId": "10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketId` | string | yes | Example: `1001`. |
| `mailboxId` | string | yes | Example: `10`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrooveHQ API returns.

## Native endpoint

Through the native GrooveHQ API, this operation is `POST /tickets/:ticketId/change_mailbox/:mailboxId` (base URL `https://api.groovehq.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-ticket-mailbox.md) for the provider-specific parameters and requirements.

