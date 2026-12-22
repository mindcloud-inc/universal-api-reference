# MailFloss: Verify Email Address

Verifies an email address with MailFloss.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/verify-email-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailFloss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/verify-email-address/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailFloss/actions/verify-email-address/run', {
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
| `email` | string | yes | The email address to verify. |
| `timeout` | number | no | Timeout in milliseconds. Max 60000; defaults to 30000. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "disposable": true,
      "domain": "string",
      "email": "ava@example.com",
      "free": true,
      "meta": "string",
      "passed": true,
      "reason": "string",
      "role": true,
      "status": "string",
      "suggestion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `disposable` | boolean | Whether the email uses a disposable domain. |
| `domain` | string | Email domain. |
| `email` | string | The checked email address. |
| `free` | boolean | Whether the email uses a free email provider. |
| `meta` | string | Additional meta information. |
| `passed` | boolean | Whether the email passed verification. |
| `reason` | string | Verification category. |
| `role` | boolean | Whether the email is role-based. |
| `status` | string | Verification status. |
| `suggestion` | string | Suggested email address, if available. |

## Native endpoint

Through the native MailFloss API, this operation is `GET /verify` (base URL `https://api.mailfloss.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-address.md) for the provider-specific parameters and requirements.

