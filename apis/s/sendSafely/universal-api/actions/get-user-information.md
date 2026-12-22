# SendSafely: Get User Information



```
POST https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-user-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendSafely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-user-information/run', {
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
      "adminUser": true,
      "betaUser": true,
      "clientKey": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "language": "string",
      "lastName": "Chen",
      "packageLife": 1,
      "publicKey": true,
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adminUser` | boolean |  |
| `betaUser` | boolean |  |
| `clientKey` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `language` | string |  |
| `lastName` | string |  |
| `packageLife` | number |  |
| `publicKey` | boolean |  |
| `response` | string |  |

## Native endpoint

Through the native SendSafely API, this operation is `GET /user/` (base URL `https://app.sendsafely.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-information.md) for the provider-specific parameters and requirements.

