# Easy Email Verification: Verify Email List

Retrieves verification results for up to 50 emails in Easy Email Verification.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyEmailVerification/actions/verify-email-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy Email Verification `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyEmailVerification/actions/verify-email-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails[]": [
      "ava@example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyEmailVerification/actions/verify-email-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails[]": ["ava@example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails[]` | array<string> | yes | List of email addresses to verify. Max size is 50. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Easy Email Verification API returns.

## Native endpoint

Through the native Easy Email Verification API, this operation is `POST /verify` (base URL `https://api.easyemailverification.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-list.md) for the provider-specific parameters and requirements.

