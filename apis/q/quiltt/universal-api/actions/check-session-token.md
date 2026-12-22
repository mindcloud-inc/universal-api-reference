# Quiltt: Check Session Token



```
POST https://connect.mindcloud.co/v2/universal/apps/quiltt/actions/check-session-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quiltt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quiltt/actions/check-session-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quiltt/actions/check-session-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionToken` | string | yes | Session token to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "environmentId": "string",
      "expiration": 1,
      "expiresAt": "string",
      "token": "string",
      "userId": "string",
      "userUuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `environmentId` | string |  |
| `expiration` | number |  |
| `expiresAt` | string |  |
| `token` | string |  |
| `userId` | string |  |
| `userUuid` | string |  |

## Native endpoint

Through the native Quiltt API, this operation is `GET https://auth.quiltt.io/v1/users/session` (base URL `https://api.quiltt.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-session-token.md) for the provider-specific parameters and requirements.

