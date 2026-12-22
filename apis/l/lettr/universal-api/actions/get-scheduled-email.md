# Lettr: Get Scheduled Email



```
POST https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-scheduled-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lettr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-scheduled-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lettr/actions/get-scheduled-email/run', {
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
| `transmissionId` | string | no | Scheduled transmission identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "events": [
          {}
        ],
        "from": "string",
        "from_name": "Ava Chen",
        "num_recipients": 1,
        "recipients": [
          "string"
        ],
        "scheduled_at": "2026-05-07T12:00:00.000Z",
        "state": "string",
        "subject": "string",
        "transmission_id": "string"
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
| `data` | object | Scheduled transmission payload. |
| `data.events` | array<object> | Delivery events when the scheduled transmission has already been processed. |
| `data.from` | string | Sender email address. |
| `data.from_name` | string | Sender display name when present. |
| `data.num_recipients` | number | Recipient count. |
| `data.recipients` | array<string> | Recipient email addresses. |
| `data.scheduled_at` | date | Scheduled send timestamp. |
| `data.state` | string | Transmission state. |
| `data.subject` | string | Email subject. |
| `data.transmission_id` | string | Scheduled transmission ID. |
| `message` | string | Scheduled email detail status message. |

## Native endpoint

Through the native Lettr API, this operation is `GET /emails/scheduled/:transmissionId` (base URL `https://app.lettr.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scheduled-email.md) for the provider-specific parameters and requirements.

