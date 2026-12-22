# Monetizze: Generate Access Token

Retrieves an API access token from Monetizze.

```
POST https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/generate-access-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monetizze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/generate-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/generate-access-token/run', {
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
      "expire": "2026-05-07T12:00:00.000Z",
      "token": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expire` | date | Token expiration timestamp. |
| `token` | string | Temporary Monetizze API token. |
| `user_id` | string | Monetizze user id returned with the generated token. |

## Native endpoint

Through the native Monetizze API, this operation is `GET /token` (base URL `https://api.monetizze.com.br/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-access-token.md) for the provider-specific parameters and requirements.

