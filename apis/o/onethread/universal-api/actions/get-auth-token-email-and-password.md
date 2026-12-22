# Onethread: Get Auth Token (Email and Password)



```
POST https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-auth-token-email-and-password/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onethread `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-auth-token-email-and-password/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-auth-token-email-and-password/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | no | Default: `{{credentials.username}}`. |
| `password` | string | no | Default: `{{credentials.password}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessToken": "string",
      "refreshToken": "string",
      "success": true,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessToken` | string |  |
| `refreshToken` | string |  |
| `success` | boolean |  |
| `user` | object |  |

## Native endpoint

Through the native Onethread API, this operation is `POST /accounts/login` (base URL `https://api.onethread.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-auth-token-email-and-password.md) for the provider-specific parameters and requirements.

