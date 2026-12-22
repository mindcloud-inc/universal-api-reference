# Webex Interact: Retrieve scheduled SMS request

Finds a scheduled SMS request in Webex Interact by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-scheduled-sms-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webex Interact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-scheduled-sms-request/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/retrieve-scheduled-sms-request/run', {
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
| `id` | string | yes | Scheduled SMS request ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "message_body": "string",
      "name": "Ava Chen",
      "request_type": "string",
      "scheduled_at": "2026-05-07T12:00:00.000Z",
      "sender_name": "Ava Chen",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Scheduled request ID. |
| `message_body` | string | Scheduled SMS message body. |
| `name` | string | Scheduled request name. |
| `request_type` | string | Request type returned by the API. |
| `scheduled_at` | date | Scheduled send time. |
| `sender_name` | string | Sender name used for the scheduled request. |
| `status` | string | Scheduled request status. |
| `type` | string | Scheduled request type. |

## Native endpoint

Through the native Webex Interact API, this operation is `POST /campaigns/v1/scheduled` (base URL `https://api.webexinteract.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-scheduled-sms-request.md) for the provider-specific parameters and requirements.

