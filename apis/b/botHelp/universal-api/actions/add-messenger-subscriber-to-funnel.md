# BotHelp: Add Messenger Subscriber To Funnel

Adds a subscriber to a funnel by Facebook Messenger user ID in BotHelp.

```
POST https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/add-messenger-subscriber-to-funnel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotHelp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/add-messenger-subscriber-to-funnel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "funnelReferral": "string",
    "messenger_user_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/add-messenger-subscriber-to-funnel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "funnelReferral": "string",
      "messenger_user_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `funnelReferral` | string | yes | Sequence/funnel referral to add the subscriber to. |
| `messenger_user_id` | string | yes | Facebook Messenger user PSID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native BotHelp API, this operation is `POST /v2/subscribers/messenger/:messenger_user_id/funnel` (base URL `https://api.bothelp.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-messenger-subscriber-to-funnel.md) for the provider-specific parameters and requirements.

