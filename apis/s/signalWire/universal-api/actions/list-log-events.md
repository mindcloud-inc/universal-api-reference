# SignalWire: List Log Events

Retrieves voice log events from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-log-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-log-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-log-events/run', {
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
| `id` | string | yes | Unique ID of the log. This is the segment_id you can find in Relay call details in your Dashboard UI or in return objects when using the SDK. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": {},
      "event_at": "2026-05-07T12:00:00.000Z",
      "level": "string",
      "log_id": "string",
      "name": "Ava Chen",
      "project_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | object | Additional details about the event. Structure varies by event type. |
| `event_at` | date | Timestamp when the event occurred. |
| `level` | string | Log level of the event. |
| `log_id` | string | Unique identifier for the log. |
| `name` | string | Name of the event. |
| `project_id` | string | Unique identifier for the project. |

## Native endpoint

Through the native SignalWire API, this operation is `GET /voice/logs/{id}/events` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-log-events.md) for the provider-specific parameters and requirements.

