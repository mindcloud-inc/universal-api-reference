# Vector Vault: Authenticate



```
POST https://connect.mindcloud.co/v2/universal/apps/vectorVault/actions/authenticate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vector Vault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectorVault/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "{{credentials.email}}",
    "apiKey": "{{credentials.apiKey}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectorVault/actions/authenticate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "{{credentials.email}}",
      "apiKey": "{{credentials.apiKey}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The Vector Vault account email. Default: `{{credentials.email}}`. |
| `apiKey` | string | yes | The Vector Vault API key. Default: `{{credentials.apiKey}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access_token": "string",
      "refresh_token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_token` | string |  |
| `refresh_token` | string |  |

## Native endpoint

Through the native Vector Vault API, this operation is `POST login_with_api` (base URL `https://api.vectorvault.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/authenticate.md) for the provider-specific parameters and requirements.

