# Chatwork: Get My Status



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-my-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-my-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/get-my-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "mentionNum": 1,
      "mentionRoomNum": 1,
      "mytaskNum": 1,
      "mytaskRoomNum": 1,
      "unreadNum": 1,
      "unreadRoomNum": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mentionNum` | number |  |
| `mentionRoomNum` | number |  |
| `mytaskNum` | number |  |
| `mytaskRoomNum` | number |  |
| `unreadNum` | number |  |
| `unreadRoomNum` | number |  |

## Native endpoint

Through the native Chatwork API, this operation is `GET /my/status` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-status.md) for the provider-specific parameters and requirements.

