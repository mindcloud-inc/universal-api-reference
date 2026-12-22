# Teyuto: Generate Session

Creates an authenticated session in Teyuto.

```
POST https://connect.mindcloud.co/v2/universal/apps/teyuto/actions/generate-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teyuto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teyuto/actions/generate-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teyuto/actions/generate-session/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | User ID to generate a session for when using the API key flow. |
| `expiration` | number | no | Validity of the session in seconds. |
| `clientUserId` | string | no | Custom client user ID to associate with the session. |
| `email` | string | no | User email for the email/password session flow. |
| `password` | string | no | User password for the email/password session flow. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Teyuto API returns.

## Native endpoint

Through the native Teyuto API, this operation is `POST /sessions` (base URL `https://api.teyuto.tv/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-session.md) for the provider-specific parameters and requirements.

