# UserCheck: Validate Email

Retrieves email validation details from UserCheck.

```
POST https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/validate-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UserCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/validate-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/validate-email/run', {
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
| `email` | string | yes | Email address to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": true,
      "blocklisted": true,
      "did_you_mean": "string",
      "disposable": true,
      "disposable_provider": "string",
      "domain": "string",
      "domain_age_in_days": 1,
      "domain_authority": 1,
      "email": "ava@example.com",
      "mx": true,
      "mx_providers": [
        {}
      ],
      "mx_records": [
        {}
      ],
      "normalized_email": "ava@example.com",
      "public_domain": true,
      "relay_domain": true,
      "role_account": true,
      "spam": true,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | boolean |  |
| `blocklisted` | boolean |  |
| `did_you_mean` | string |  |
| `disposable` | boolean |  |
| `disposable_provider` | string |  |
| `domain` | string |  |
| `domain_age_in_days` | number |  |
| `domain_authority` | number |  |
| `email` | string |  |
| `mx` | boolean |  |
| `mx_providers` | array<object> |  |
| `mx_records` | array<object> |  |
| `normalized_email` | string |  |
| `public_domain` | boolean |  |
| `relay_domain` | boolean |  |
| `role_account` | boolean |  |
| `spam` | boolean |  |
| `status` | number |  |

## Native endpoint

Through the native UserCheck API, this operation is `GET /email/:email` (base URL `https://api.usercheck.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email.md) for the provider-specific parameters and requirements.

