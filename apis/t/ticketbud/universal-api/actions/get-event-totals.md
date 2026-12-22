# Ticketbud: Get Event Totals

Retrieves event totals from Ticketbud.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/get-event-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketbud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/get-event-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/get-event-totals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Ticketbud event ID to retrieve totals for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "event": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `event` | object | The totals payload for the requested Ticketbud event. |

## Native endpoint

Through the native Ticketbud API, this operation is `GET /events/:id/totals.json` (base URL `https://api.ticketbud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-totals.md) for the provider-specific parameters and requirements.

