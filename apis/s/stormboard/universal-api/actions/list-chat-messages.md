# Stormboard: List Chat Messages

Retrieves chat messages from a Storm in Stormboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/list-chat-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stormboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/list-chat-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stormId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/list-chat-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stormId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stormId` | number | yes | Storm ID from the Stormboard share dialog or related storm record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "messages": [
        {
          "created": "string",
          "isnew": true,
          "msg": "string",
          "storm": 1,
          "user": {
            "id": 1,
            "name": "Ava Chen"
          }
        }
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `messages` | array<object> |  |
| `messages[].created` | string |  |
| `messages[].isnew` | boolean |  |
| `messages[].msg` | string |  |
| `messages[].storm` | number |  |
| `messages[].user` | object |  |
| `messages[].user.id` | number |  |
| `messages[].user.name` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Stormboard API, this operation is `GET /chat/:storm_id/list` (base URL `https://api.stormboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chat-messages.md) for the provider-specific parameters and requirements.

