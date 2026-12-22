# QWIC: Set Events Webhook URL

Updates the events webhook URL in QWIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/set-events-webhook-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QWIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/set-events-webhook-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "webhookUrl": "https://example.com",
    "subscribedEvents[]": [
      {}
    ],
    "isEnabled": true,
    "token": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/set-events-webhook-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "webhookUrl": "https://example.com",
      "subscribedEvents[]": [{}],
      "isEnabled": true,
      "token": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | The account ID. |
| `webhookUrl` | string | yes | The webhook endpoint URL. |
| `subscribedEvents[]` | array<object> | yes | The subscribed event objects. |
| `isEnabled` | boolean | yes | Whether the webhook is enabled. |
| `token` | string | yes | The webhook verification token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native QWIC API, this operation is `POST /v1/accounts/:account_id/webhook` (base URL `https://app.qwic.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-events-webhook-url.md) for the provider-specific parameters and requirements.

