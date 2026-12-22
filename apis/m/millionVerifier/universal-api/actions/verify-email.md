# MillionVerifier: Verify Email

Verifies an email address in MillionVerifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/verify-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MillionVerifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "[email protected]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/verify-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "[email protected]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to verify in real time. Example: `[email protected]`. |
| `timeout` | number | no | Time in seconds before the verification request times out. Default: `20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credits": 1,
      "didyoumean": "string",
      "email": "ava@example.com",
      "error": "string",
      "executiontime": 1,
      "free": true,
      "livemode": true,
      "quality": "string",
      "result": "string",
      "resultcode": 1,
      "role": true,
      "subresult": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits` | number |  |
| `didyoumean` | string |  |
| `email` | string |  |
| `error` | string |  |
| `executiontime` | number |  |
| `free` | boolean |  |
| `livemode` | boolean |  |
| `quality` | string |  |
| `result` | string |  |
| `resultcode` | number |  |
| `role` | boolean |  |
| `subresult` | string |  |

## Native endpoint

Through the native MillionVerifier API, this operation is `GET /api/v3` (base URL `https://api.millionverifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email.md) for the provider-specific parameters and requirements.

