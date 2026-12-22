# BotStar: Get User Info



```
POST https://connect.mindcloud.co/v2/universal/apps/botStar/actions/get-user-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotStar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botStar/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botStar/actions/get-user-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | string | yes |  |
| `userId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "birthday": "2026-05-07T12:00:00.000Z",
      "board_id": "string",
      "channel": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "ip": "string",
      "last_name": "Chen",
      "locale": "string",
      "name": "Ava Chen",
      "otn_topics": [
        {
          "expired_at": 1,
          "id": "string",
          "name": "Ava Chen",
          "token": "string"
        }
      ],
      "picture": "string",
      "some_custom_attributes1": "string",
      "tags": [
        "string"
      ],
      "timezone": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birthday` | date |  |
| `board_id` | string |  |
| `channel` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `ip` | string |  |
| `last_name` | string |  |
| `locale` | string |  |
| `name` | string |  |
| `otn_topics[].expired_at` | number |  |
| `otn_topics[].id` | string |  |
| `otn_topics[].name` | string |  |
| `otn_topics[].token` | string |  |
| `picture` | string |  |
| `some_custom_attributes1` | string |  |
| `tags[]` | string |  |
| `timezone` | number |  |

## Native endpoint

Through the native BotStar API, this operation is `GET /bots/:botId/users/:userId` (base URL `https://apis.botstar.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-info.md) for the provider-specific parameters and requirements.

