# Instant: Create Refresh Token by Email

Creates a refresh token in Instant by email.

```
POST https://connect.mindcloud.co/v2/universal/apps/instant/actions/create-refresh-token-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instant `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instant/actions/create-refresh-token-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instant/actions/create-refresh-token-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | User email address to issue a refresh token for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": true,
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | boolean | Whether a new user was created. |
| `user` | object | Instant user with the issued refresh token. |

## Native endpoint

Through the native Instant API, this operation is `POST /admin/refresh_tokens` (base URL `https://api.instantdb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-refresh-token-by-email.md) for the provider-specific parameters and requirements.

