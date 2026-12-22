# CloudConvert: Get Current User

Retrieves the current user from CloudConvert.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudConvert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudConvert/actions/get-current-user/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "credits": 1,
      "email": "ava@example.com",
      "id": 1,
      "links": {
        "self": "https://example.com"
      },
      "paying": true,
      "taskRegion": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `credits` | number |  |
| `email` | string |  |
| `id` | number |  |
| `links.self` | string |  |
| `paying` | boolean |  |
| `taskRegion` | string |  |
| `username` | string |  |

## Native endpoint

Through the native CloudConvert API, this operation is `GET /users/me` (base URL `https://api.cloudconvert.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

