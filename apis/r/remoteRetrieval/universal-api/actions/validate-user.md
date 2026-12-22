# Remote Retrieval: Validate User

Validates a user in Remote Retrieval.

```
POST https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/validate-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Remote Retrieval `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/validate-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/remoteRetrieval/actions/validate-user/run', {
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
      "email": "ava@example.com",
      "message": "string",
      "phone": "string",
      "response_code": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Email address associated with the API key. |
| `message` | string | Validation result message. |
| `phone` | string | Phone number returned by the validation endpoint. |
| `response_code` | number | Remote Retrieval response code. |
| `status` | string | Validation status. |

## Native endpoint

Through the native Remote Retrieval API, this operation is `GET /api/v1/validate/user` (base URL `https://www.remoteretrieval.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-user.md) for the provider-specific parameters and requirements.

