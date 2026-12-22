# Octadesk: List Ticket Interactions

Retrieves interactions for an Octadesk ticket.

```
POST https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-ticket-interactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Octadesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-ticket-interactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/list-ticket-interactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handlers` | boolean | no | Return only handler interactions |
| `number` | string | yes | Ticket number |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Octadesk API returns.

## Native endpoint

Through the native Octadesk API, this operation is `GET /tickets/:number/interactions` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ticket-interactions.md) for the provider-specific parameters and requirements.

