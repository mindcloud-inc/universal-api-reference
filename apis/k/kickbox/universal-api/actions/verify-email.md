# Kickbox: Verify Email

Verifies an email address with Kickbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/kickbox/actions/verify-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kickbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kickbox/actions/verify-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kickbox/actions/verify-email/run', {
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
| `email` | string | yes | The email address to verify, URL-encoded. |
| `timeout` | number | no | Maximum time in milliseconds for the verification request. Default 6000, maximum 30000. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accept_all": true,
      "did_you_mean": "string",
      "disposable": true,
      "domain": "string",
      "email": "ava@example.com",
      "free": true,
      "message": "string",
      "reason": "string",
      "result": "string",
      "role": true,
      "sendex": 1,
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
| `accept_all` | boolean | Whether the domain appears configured as accept-all. |
| `did_you_mean` | string | Suggested correction for a likely typo in the email address. |
| `disposable` | boolean | Whether the address appears disposable or temporary. |
| `domain` | string | Domain portion of the email address. |
| `email` | string | Normalized email address returned by Kickbox. |
| `free` | boolean | Whether the address belongs to a free email provider. |
| `message` | string | Provider message returned with the verification result. |
| `reason` | string | Specific reason associated with the verification outcome. |
| `result` | string | Top-level verification outcome for the email address. |
| `role` | boolean | Whether the address appears to be a role account. |
| `sendex` | number | Kickbox Sendex quality score for the email address. |
| `success` | boolean | Whether the verification request succeeded. |
| `user` | string | Local-part user portion of the email address. |

## Native endpoint

Through the native Kickbox API, this operation is `GET /verify` (base URL `https://api.kickbox.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email.md) for the provider-specific parameters and requirements.

