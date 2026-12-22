# Email Domain Checker: Check Domain



```
POST https://connect.mindcloud.co/v2/universal/apps/emailDomainChecker/actions/check-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Email Domain Checker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailDomainChecker/actions/check-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "mightora.io"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailDomainChecker/actions/check-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "mightora.io"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Email address or email domain to check. Defaults to mightora.io for a reliable scaffold test. Default: `mightora.io`. Example: `mightora.io`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email_delivered_to": "ava@example.com",
      "email_delivered_to_array": [
        "ava@example.com"
      ],
      "message": "string",
      "message_from_developer": "string",
      "more_info": "https://example.com",
      "valid_email_domain": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email_delivered_to` | string | Mail server where email for the domain will be delivered. |
| `email_delivered_to_array` | array<string> | Mail servers where email for the domain will be delivered. |
| `message` | string | Human-readable result message from the email checker. |
| `message_from_developer` | string | Message from the developer about the platform or API. |
| `more_info` | string | More information link for the tool. |
| `valid_email_domain` | boolean | Whether the email domain is valid. |

## Native endpoint

Through the native Email Domain Checker API, this operation is `GET /checkDomain/` (base URL `https://api.mightora.io/emailDomainChecker`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-domain.md) for the provider-specific parameters and requirements.

