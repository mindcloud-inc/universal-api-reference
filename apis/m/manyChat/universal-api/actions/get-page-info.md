# ManyChat: Get Page Info

Retrieves connected page details from ManyChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/get-page-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ManyChat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/get-page-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/get-page-info/run', {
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
      "about": {},
      "avatarLink": {},
      "category": {},
      "description": {},
      "id": {},
      "isPro": true,
      "name": "Ava Chen",
      "timezone": "string",
      "username": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `about` | object |  |
| `avatarLink` | object |  |
| `category` | object |  |
| `description` | object |  |
| `id` | object |  |
| `isPro` | boolean |  |
| `name` | string |  |
| `timezone` | string |  |
| `username` | object |  |

## Native endpoint

Through the native ManyChat API, this operation is `GET /fb/page/getInfo` (base URL `https://api.manychat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-info.md) for the provider-specific parameters and requirements.

