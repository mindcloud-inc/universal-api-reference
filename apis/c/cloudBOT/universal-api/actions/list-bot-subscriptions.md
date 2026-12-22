# Cloud BOT: List Bot Subscriptions

Retrieves bot subscriptions from Cloud BOT.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/list-bot-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloud BOT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/list-bot-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicId": "string",
    "botId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudBOT/actions/list-bot-subscriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicId": "string",
      "botId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicId` | string | yes |  |
| `botId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callbackEmails": {},
      "callbackEndpoint": "string",
      "callbackType": "string",
      "code": 1,
      "disabled": true,
      "event": "string",
      "language": "string",
      "subscribeId": 1,
      "unsubscribeEndpoint": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackEmails` | object | Callback email settings for mailhook subscriptions |
| `callbackEndpoint` | string | Callback endpoint URL |
| `callbackType` | string | Callback type |
| `code` | number | Response status code |
| `disabled` | boolean | Whether the subscription is disabled |
| `event` | string | Subscription event |
| `language` | string | Subscription language |
| `subscribeId` | number | Subscription ID |
| `unsubscribeEndpoint` | string | Endpoint used to unsubscribe |

## Native endpoint

Through the native Cloud BOT API, this operation is `GET /:public_id/bots/:bot_id/subscriptions` (base URL `https://api.c-bot.pro`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bot-subscriptions.md) for the provider-specific parameters and requirements.

