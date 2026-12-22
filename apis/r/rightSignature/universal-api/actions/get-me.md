# RightSignature: Get Me

Retrieves the authenticated RightSignature user profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-me/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RightSignature `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-me/run', {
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
      "avatarUrl": "https://example.com",
      "cancellationDate": "string",
      "canSendDocuments": true,
      "company": "string",
      "email": "ava@example.com",
      "id": "string",
      "isGracePeriod": true,
      "name": "Ava Chen",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string |  |
| `cancellationDate` | string |  |
| `canSendDocuments` | boolean |  |
| `company` | string |  |
| `email` | string |  |
| `id` | string |  |
| `isGracePeriod` | boolean |  |
| `name` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native RightSignature API, this operation is `GET /me` (base URL `https://api.rightsignature.com/public/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-me.md) for the provider-specific parameters and requirements.

