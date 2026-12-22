# WhatsScale: Test Authentication

Retrieves your authentication details from WhatsScale.

```
POST https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/test-authentication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhatsScale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/test-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whatsScale/actions/test-authentication/run', {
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
      "message": "string",
      "sessions": [
        {}
      ],
      "success": true,
      "user": {
        "email": "ava@example.com",
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `sessions` | array<object> |  |
| `success` | boolean |  |
| `user` | object |  |
| `user.email` | string |  |
| `user.id` | string |  |

## Native endpoint

Through the native WhatsScale API, this operation is `GET /api/auth/test` (base URL `https://proxy.whatsscale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-authentication.md) for the provider-specific parameters and requirements.

