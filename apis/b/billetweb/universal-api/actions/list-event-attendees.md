# Billetweb: List Event Attendees

Retrieves attendees for a Billetweb event.

```
POST https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-event-attendees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billetweb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-event-attendees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-event-attendees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Event identifier. |
| `lastUpdate` | number | no | Only return attendees updated after this Unix timestamp. |
| `since` | number | no | Only return attendees updated during the last N minutes. |
| `to` | number | no | Only return attendees modified before this Unix timestamp. |
| `session` | string | no | Filter by a specific session identifier. |
| `futurSessions` | boolean | no | Only include non-past sessions. |
| `used` | number | no | Filter by check-in state. |
| `ticket` | number | no | Filter by ticket identifier. |
| `email` | string | no | Filter by buyer email. |
| `extId` | string | no | Filter by external ticket identifier. |
| `barcode` | string | no | Filter by barcode. |
| `disabled` | number | no | Include refunded or canceled tickets. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billetweb API returns.

## Native endpoint

Through the native Billetweb API, this operation is `GET /event/:id/attendees` (base URL `https://www.billetweb.fr/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-attendees.md) for the provider-specific parameters and requirements.

