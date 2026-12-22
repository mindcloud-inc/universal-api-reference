# QuickEmailVerification: Verify Email in Sandbox Mode

Retrieves a simulated email verification result from QuickEmailVerification.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickEmailVerification/actions/verify-email-in-sandbox-mode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickEmailVerification `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickEmailVerification/actions/verify-email-in-sandbox-mode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "safe-to-send@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickEmailVerification/actions/verify-email-in-sandbox-mode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "safe-to-send@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to test against QuickEmailVerification sandbox responses. Example: `safe-to-send@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `allowedIp` | boolean | no | Optional sandbox flag to simulate IP allowlist failures. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accept_all": "string",
      "did_you_mean": "string",
      "disposable": "string",
      "domain": "string",
      "email": "ava@example.com",
      "free": "string",
      "message": "string",
      "reason": "string",
      "result": "string",
      "role": "string",
      "safe_to_send": "string",
      "success": "string",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accept_all` | string |  |
| `did_you_mean` | string |  |
| `disposable` | string |  |
| `domain` | string |  |
| `email` | string |  |
| `free` | string |  |
| `message` | string |  |
| `reason` | string |  |
| `result` | string |  |
| `role` | string |  |
| `safe_to_send` | string |  |
| `success` | string |  |
| `user` | string |  |

## Native endpoint

Through the native QuickEmailVerification API, this operation is `GET /verify/sandbox` (base URL `https://api.quickemailverification.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-in-sandbox-mode.md) for the provider-specific parameters and requirements.

