# Billetweb: List Event Sessions

Retrieves sessions for a Billetweb event.

```
POST https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-event-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billetweb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-event-sessions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-event-sessions/run', {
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
| `past` | boolean | no | Include past sessions. |
| `lastUpdate` | number | no | Only return sessions updated after this Unix timestamp. |
| `disabled` | number | no | Filter by visibility state. |
| `pastBy` | number | no | Include sessions ended within the last X days. |
| `startFrom` | number | no | Filter from this session start Unix timestamp. |
| `startTo` | number | no | Filter until this session start Unix timestamp. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billetweb API returns.

## Native endpoint

Through the native Billetweb API, this operation is `GET /event/:id/dates` (base URL `https://www.billetweb.fr/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-sessions.md) for the provider-specific parameters and requirements.

