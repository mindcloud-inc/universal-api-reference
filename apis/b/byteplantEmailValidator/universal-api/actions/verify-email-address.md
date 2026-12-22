# Byteplant Email Validator: Verify Email Address

Retrieves email deliverability details from Byteplant Email Validator.

```
POST https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/verify-email-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Byteplant Email Validator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/verify-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/verify-email-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "name@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Email address to validate. Example: `name@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeout` | number | no | Timeout in seconds (default 10, min 5, max 300). Example: `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": "string",
      "freemail": true,
      "info": "string",
      "ratelimitRemain": 1,
      "ratelimitSeconds": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | string | Detailed validation status description. |
| `freemail` | boolean | Whether the address uses a freemail provider. |
| `info` | string | Short validation status description. |
| `ratelimitRemain` | number | Remaining requests in the current rate-limit window. |
| `ratelimitSeconds` | number | Seconds remaining in the current rate-limit window. |
| `status` | number | Byteplant validation status code. |

## Native endpoint

Through the native Byteplant Email Validator API, this operation is `GET /api/verify` (base URL `https://api.email-validator.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-address.md) for the provider-specific parameters and requirements.

