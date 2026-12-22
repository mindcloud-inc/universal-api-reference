# Botbaba: Create Bot User



```
POST https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/create-bot-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botbaba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/create-bot-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1,
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/create-bot-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1,
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | number | yes | Bot identifier. |
| `name` | string | yes | Bot user name. |
| `mobile` | string | no | Bot user mobile number. |
| `email` | string | no | Bot user email. |
| `gender` | string | no | Bot user gender. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botUserId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botUserId` | number |  |

## Native endpoint

Through the native Botbaba API, this operation is `POST /api/InsertBotUser` (base URL `https://app.botbaba.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-bot-user.md) for the provider-specific parameters and requirements.

