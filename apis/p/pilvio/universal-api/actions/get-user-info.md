# Pilvio: Get User Info



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-user-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-user-info/run', {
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
      "cookieId": "string",
      "id": 1,
      "lastActivity": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "profileData": {
        "avatar": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cookieId` | string |  |
| `id` | number |  |
| `lastActivity` | date |  |
| `name` | string |  |
| `profileData.avatar` | string |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /user-resource/user` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-info.md) for the provider-specific parameters and requirements.

