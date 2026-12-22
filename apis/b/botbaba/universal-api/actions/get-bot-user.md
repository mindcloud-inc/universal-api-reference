# Botbaba: Get Bot User



```
POST https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/get-bot-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botbaba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/get-bot-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botUserId": 1,
    "botId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/get-bot-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botUserId": 1,
      "botId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botUserId` | number | yes | The Botbaba bot user identifier. |
| `botId` | number | yes | The Botbaba bot identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": 1,
      "botTags": [
        {}
      ],
      "botUserFields": [
        {}
      ],
      "botUserId": 1,
      "email": "ava@example.com",
      "gender": "string",
      "mobile": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | number |  |
| `botTags` | array<object> |  |
| `botUserFields` | array<object> |  |
| `botUserId` | number |  |
| `email` | string |  |
| `gender` | string |  |
| `mobile` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Botbaba API, this operation is `GET /api/GetBotUserById` (base URL `https://app.botbaba.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bot-user.md) for the provider-specific parameters and requirements.

