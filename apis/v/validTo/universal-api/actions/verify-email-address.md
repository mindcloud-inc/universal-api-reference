# validTo: Verify Email Address

Verifies an email address with validTo.

```
POST https://connect.mindcloud.co/v2/universal/apps/validTo/actions/verify-email-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a validTo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/validTo/actions/verify-email-address/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/validTo/actions/verify-email-address/run', {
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
| `email` | string | yes | The email address to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptAll": 1,
      "disposable": 1,
      "domain": "string",
      "email": "ava@example.com",
      "freeEmail": 1,
      "message": "string",
      "result": "string",
      "role": 1,
      "spamtrap": 1,
      "success": true,
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptAll` | number | Whether the domain accepts mail for any address. |
| `disposable` | number | Whether the email is disposable. |
| `domain` | string | The domain part of the verified email address. |
| `email` | string | The verified email address. |
| `freeEmail` | number | Whether the email uses a free email provider. |
| `message` | string | Human-readable result description from validTo. |
| `result` | string | Verification outcome for the email address. |
| `role` | number | Whether the email is a role address. |
| `spamtrap` | number | Whether the email is a spam trap. |
| `success` | boolean | Whether the verification request succeeded. |
| `user` | string | The local-part of the verified email address. |

## Native endpoint

Through the native validTo API, this operation is `GET /verify` (base URL `https://api.validto.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-address.md) for the provider-specific parameters and requirements.

