# Hunter: Verify Email



```
POST https://connect.mindcloud.co/v2/universal/apps/hunter/actions/verify-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hunter/actions/verify-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hunter/actions/verify-email/run', {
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
| `email` | string | yes | Email address to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptAll": true,
      "block": true,
      "disposable": true,
      "email": "ava@example.com",
      "gibberish": true,
      "mxRecords": true,
      "regexp": true,
      "result": "string",
      "score": 1,
      "smtpCheck": true,
      "smtpServer": true,
      "sources": [
        {}
      ],
      "status": "string",
      "webmail": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptAll` | boolean |  |
| `block` | boolean |  |
| `disposable` | boolean |  |
| `email` | string |  |
| `gibberish` | boolean |  |
| `mxRecords` | boolean |  |
| `regexp` | boolean |  |
| `result` | string |  |
| `score` | number |  |
| `smtpCheck` | boolean |  |
| `smtpServer` | boolean |  |
| `sources` | array<object> |  |
| `status` | string |  |
| `webmail` | boolean |  |

## Native endpoint

Through the native Hunter API, this operation is `GET /email-verifier` (base URL `https://api.hunter.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email.md) for the provider-specific parameters and requirements.

