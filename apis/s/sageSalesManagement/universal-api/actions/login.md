# Sage Sales Management: Login

Retrieves a session key from Sage Sales Management.

```
POST https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/login/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sage Sales Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/login/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "{{credentials.publicKey}}",
    "password": "{{credentials.privateKey}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/login/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "{{credentials.publicKey}}",
      "password": "{{credentials.privateKey}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Public API key sent to the login endpoint as the username. Default: `{{credentials.publicKey}}`. |
| `password` | string | yes | Private API key sent to the login endpoint as the password. Default: `{{credentials.privateKey}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `token` | string | Session token |

## Native endpoint

Through the native Sage Sales Management API, this operation is `POST /login` (base URL `https://api.forcemanager.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/login.md) for the provider-specific parameters and requirements.

