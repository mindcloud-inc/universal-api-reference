# Instantly: Test Account Vitals

Retrieves account vitals test results from Instantly.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantly/actions/test-account-vitals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instantly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/test-account-vitals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/test-account-vitals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accounts[]` | array<string> | no | Email accounts to test. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "message": "string",
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Email account. |
| `message` | string | Vitals message. |
| `status` | string | Vitals status. |
| `success` | boolean | Whether the vitals check succeeded. |

## Native endpoint

Through the native Instantly API, this operation is `POST /api/v2/accounts/test/vitals` (base URL `https://api.instantly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-account-vitals.md) for the provider-specific parameters and requirements.

