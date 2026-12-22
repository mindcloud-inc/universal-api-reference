# Diffy: Exchange API Key for Token

Creates an access token in Diffy.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffy/actions/exchange-api-key-for-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffy/actions/exchange-api-key-for-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiKey": "{{credentials.apiKey}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffy/actions/exchange-api-key-for-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `apiKey` | string | yes | Diffy API key used for the /auth/key login exchange. Default: `{{credentials.apiKey}}`. |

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
| `token` | string | Bearer token returned by Diffy after API key login. |

## Native endpoint

Through the native Diffy API, this operation is `POST /auth/key` (base URL `https://app.diffy.website/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/exchange-api-key-for-token.md) for the provider-specific parameters and requirements.

