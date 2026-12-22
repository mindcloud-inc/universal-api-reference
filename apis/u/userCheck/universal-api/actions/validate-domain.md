# UserCheck: Validate Domain

Retrieves domain validation details from UserCheck.

```
POST https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/validate-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UserCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/validate-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/validate-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocklisted": true,
      "did_you_mean": "string",
      "disposable": true,
      "disposable_provider": "string",
      "domain": "string",
      "domain_age_in_days": 1,
      "domain_authority": 1,
      "mx": true,
      "mx_providers": [
        {}
      ],
      "mx_records": [
        {}
      ],
      "public_domain": true,
      "relay_domain": true,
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
| `blocklisted` | boolean |  |
| `did_you_mean` | string |  |
| `disposable` | boolean |  |
| `disposable_provider` | string |  |
| `domain` | string |  |
| `domain_age_in_days` | number |  |
| `domain_authority` | number |  |
| `mx` | boolean |  |
| `mx_providers` | array<object> |  |
| `mx_records` | array<object> |  |
| `public_domain` | boolean |  |
| `relay_domain` | boolean |  |
| `spam` | boolean |  |
| `status` | number |  |

## Native endpoint

Through the native UserCheck API, this operation is `GET /domain/:domain` (base URL `https://api.usercheck.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-domain.md) for the provider-specific parameters and requirements.

