# Renderly: Verify API Key

Verifies an API key in Renderly.

```
POST https://connect.mindcloud.co/v2/universal/apps/renderly/actions/verify-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Renderly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/renderly/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/renderly/actions/verify-api-key/run', {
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
      "apiKeyCreatedAt": "2026-05-07T12:00:00.000Z",
      "apiKeyLastUsed": "2026-05-07T12:00:00.000Z",
      "apiKeyPrefix": "string",
      "credits": 1,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKeyCreatedAt` | date |  |
| `apiKeyLastUsed` | date |  |
| `apiKeyPrefix` | string |  |
| `credits` | number |  |
| `email` | string |  |
| `name` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Renderly API, this operation is `POST /auth/verify` (base URL `https://renderly.video/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-api-key.md) for the provider-specific parameters and requirements.

