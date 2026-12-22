# BotHelp: List Bot Steps

Retrieves step details for a bot in BotHelp.

```
POST https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/list-bot-steps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotHelp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/list-bot-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bot_referral": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHelp/actions/list-bot-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bot_referral": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bot_referral` | string | yes | Bot referral identifier from BotHelp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "referral": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `referral` | string | Step referral identifier. |
| `title` | string | Step title. |

## Native endpoint

Through the native BotHelp API, this operation is `GET /v1/bots/:bot_referral/steps` (base URL `https://api.bothelp.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bot-steps.md) for the provider-specific parameters and requirements.

