# WotNot: Create Bot

Creates a new bot in WotNot.

```
POST https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/create-bot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WotNot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/create-bot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "templateId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wotNot/actions/create-bot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "templateId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Name for the new bot |
| `templateId` | number | yes | Reference bot ID to clone from |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bot_key": "string",
      "id": 1,
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot_key` | string |  |
| `id` | number |  |
| `ok` | boolean |  |

## Native endpoint

Through the native WotNot API, this operation is `POST /v1/bot` (base URL `https://api.wotnot.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-bot.md) for the provider-specific parameters and requirements.

