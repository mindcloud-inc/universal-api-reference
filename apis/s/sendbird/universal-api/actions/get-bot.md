# Sendbird: Get Bot



```
POST https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/get-bot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendbird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/get-bot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botUserid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/get-bot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botUserid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botUserid` | string | yes | The bot's user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botNickname": "Ava Chen",
      "botUserid": "string",
      "isEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botNickname` | string |  |
| `botUserid` | string |  |
| `isEnabled` | boolean |  |

## Native endpoint

Through the native Sendbird API, this operation is `GET /bots/:botUserid` (base URL `https://api-{{credentials.applicationId}}.sendbird.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bot.md) for the provider-specific parameters and requirements.

