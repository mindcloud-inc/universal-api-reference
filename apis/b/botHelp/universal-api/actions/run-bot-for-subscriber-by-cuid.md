# BotHelp: Run Bot For Subscriber By CUID

Runs a bot for a subscriber by CUID in BotHelp.

```
POST https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/run-bot-for-subscriber-by-cuid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotHelp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/run-bot-for-subscriber-by-cuid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botReferral": "string",
    "subscriber_cuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/run-bot-for-subscriber-by-cuid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botReferral": "string",
      "subscriber_cuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botReferral` | string | yes | Bot referral to start for the subscriber. |
| `stepReferral` | string | no | Optional bot step referral to start at a specific step. |
| `subscriber_cuid` | string | yes | BotHelp subscriber CUID. |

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

Through the native BotHelp API, this operation is `POST /v1/subscribers/cuid/:subscriber_cuid/bot` (base URL `https://api.bothelp.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-bot-for-subscriber-by-cuid.md) for the provider-specific parameters and requirements.

