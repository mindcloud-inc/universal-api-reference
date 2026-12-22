# GrooveHQ: Replace Ticket Labels

Replaces all labels on a ticket in GrooveHQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/replace-ticket-labels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrooveHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/replace-ticket-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketNumber": "1001",
    "tags[]": "support, priority"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grooveHQ/actions/replace-ticket-labels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketNumber": "1001",
      "tags[]": "support, priority"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketNumber` | string | yes | Example: `1001`. |
| `tags[]` | array<string> | yes | Accepts multiple values as an array. Example: `support, priority`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrooveHQ API returns.

## Native endpoint

Through the native GrooveHQ API, this operation is `PUT /tickets/:ticketNumber/tags` (base URL `https://api.groovehq.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-ticket-labels.md) for the provider-specific parameters and requirements.

