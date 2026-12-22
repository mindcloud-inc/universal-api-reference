# SignalWire: Get Message Log

Retrieves a message log from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/get-message-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/get-message-log/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/get-message-log/run', {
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
| `id` | string | yes | Unique ID of the log. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charge": 1,
      "charge_details": [
        {}
      ],
      "created_at": "2026-05-07T12:00:00.000Z",
      "direction": "string",
      "from": "string",
      "id": "string",
      "kind": "string",
      "number_of_segments": 1,
      "source": "string",
      "status": "string",
      "to": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `charge` | number | The charge in dollars. |
| `charge_details` | array<object> | Details on charges associated with this log. |
| `created_at` | date | Date and time when the message entry was created. |
| `direction` | string | The direction of the message. |
| `from` | string | The origin phone number. |
| `id` | string | A unique identifier for the log. |
| `kind` | string | The kind of message. |
| `number_of_segments` | number | The number of segments. |
| `source` | string | Source of this log entry. |
| `status` | string | The status of the message. |
| `to` | string | The destination phone number. |
| `type` | string | Type of this log entry. |
| `url` | string | URL for the resource associated with this log entry (if available). |

## Native endpoint

Through the native SignalWire API, this operation is `GET /messaging/logs/{id}` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message-log.md) for the provider-specific parameters and requirements.

