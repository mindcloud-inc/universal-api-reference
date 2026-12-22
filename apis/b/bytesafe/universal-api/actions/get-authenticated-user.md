# Bytesafe: Get Authenticated User

Retrieves the authenticated user from your Bytesafe workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/bytesafe/actions/get-authenticated-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bytesafe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bytesafe/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bytesafe/actions/get-authenticated-user/run', {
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
      "groups": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "plan": "string",
      "role": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `groups` | array<string> |  |
| `id` | string |  |
| `name` | string |  |
| `organizationId` | string |  |
| `plan` | string |  |
| `role` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Bytesafe API, this operation is `GET /whoami` (base URL `https://mindcloud.bytesafe.dev/api/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-authenticated-user.md) for the provider-specific parameters and requirements.

