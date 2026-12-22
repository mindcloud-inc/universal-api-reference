# Lettr: Get Email Detail



```
POST https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-email-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lettr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-email-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-email-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | no | Email request identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "events": {
          "data": {
            "event_id": "string",
            "friendly_from": "string",
            "queue_time": 1,
            "rcpt_to": "string",
            "request_id": "string",
            "subject": "string",
            "timestamp": "2026-05-07T12:00:00.000Z",
            "type": "string"
          },
          "from": "2026-05-07T12:00:00.000Z",
          "to": "2026-05-07T12:00:00.000Z",
          "total_count": 1
        }
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Email detail payload. |
| `data.events` | object | Event collection wrapper. |
| `data.events.data` | array<object> | Events for the requested email. |
| `data.events.data.event_id` | string | Event ID. |
| `data.events.data.friendly_from` | string | Sender address. |
| `data.events.data.queue_time` | number | Queue time in milliseconds when present. |
| `data.events.data.rcpt_to` | string | Recipient email address. |
| `data.events.data.request_id` | string | Email request ID. |
| `data.events.data.subject` | string | Email subject. |
| `data.events.data.timestamp` | date | Event timestamp. |
| `data.events.data.type` | string | Event type. |
| `data.events.from` | date | Range start timestamp. |
| `data.events.to` | date | Range end timestamp. |
| `data.events.total_count` | number | Total event count. |
| `message` | string | Email detail retrieval status message. |

## Native endpoint

Through the native Lettr API, this operation is `GET /emails/:requestId` (base URL `https://app.lettr.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-detail.md) for the provider-specific parameters and requirements.

