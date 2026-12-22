# 5pm: Sign In

Signs in to 5pm and returns a session ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/pm/actions/sign-in/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 5pm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pm/actions/sign-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "login": "{{credentials.login}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pm/actions/sign-in/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "login": "{{credentials.login}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `login` | string | yes | 5pm login used for the authentication signIn call. Default: `{{credentials.login}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "sessionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `sessionId` | string | 5pm session token returned by signIn. |

## Native endpoint

Through the native 5pm API, this operation is `GET /service/get/authentication/signIn` (base URL `{{credentials.workspaceUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sign-in.md) for the provider-specific parameters and requirements.

