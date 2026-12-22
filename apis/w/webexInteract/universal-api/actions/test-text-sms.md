# Webex Interact: Test text SMS

Tests an SMS message in Webex Interact.

```
POST https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/test-text-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webex Interact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/test-text-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "message_body": "string",
    "from": "string",
    "to": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webexInteract/actions/test-text-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "message_body": "string",
      "from": "string",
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
| `global_merge_fields` | object | no | Global merge fields applied to all recipients unless overridden per recipient. |
| `message_body` | string | yes | SMS message content. Required unless template ID is provided. |
| `name` | string | no | External request name returned in webhooks. |
| `from` | string | yes | Sender ID for the SMS message. |
| `to` | list<object> | yes | Array of destination objects containing recipient phone arrays and optional merge fields. |
| `skip_optout_check` | boolean | no | Bypass opt-out checks when true. |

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
| `errors` | array<object> |  |
| `messages` | array<object> |  |
| `request_id` | string |  |

## Native endpoint

Through the native Webex Interact API, this operation is `POST /v1/sms/test` (base URL `https://api.webexinteract.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-text-sms.md) for the provider-specific parameters and requirements.

