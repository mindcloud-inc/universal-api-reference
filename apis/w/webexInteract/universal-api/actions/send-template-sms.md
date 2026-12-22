# Webex Interact: Send template SMS

Sends a template SMS from Webex Interact.

```
POST https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/send-template-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webex Interact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/send-template-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "template_id": "string",
    "to": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/send-template-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "template_id": "string",
      "to": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Sender ID for the SMS message. Sender names must already exist in Webex Interact. |
| `global_merge_fields` | object | no | Global merge fields applied to all recipients unless overridden per recipient. |
| `name` | string | no | External request name returned in webhooks. |
| `schedule_at` | string | no | Future ISO 8601 date/time for scheduled sending. |
| `skip_optout_check` | boolean | no | Bypass opt-out checks when true. |
| `template_id` | string | yes | Template ID from Webex Interact. Required for template SMS. |
| `to` | list<object> | yes | Array of destination objects containing recipient phone arrays and optional merge fields. |
| `valid_until` | string | no | ISO 8601 expiry time for delivery validity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        {}
      ],
      "messages": [
        {}
      ],
      "request_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<object> | Per-recipient validation errors. |
| `messages` | array<object> | Message queue results. |
| `request_id` | string | SMS API request ID. |

## Native endpoint

Through the native Webex Interact API, this operation is `POST /v1/sms` (base URL `https://api.webexinteract.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-template-sms.md) for the provider-specific parameters and requirements.

