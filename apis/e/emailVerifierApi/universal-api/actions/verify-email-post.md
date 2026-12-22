# Email Verifier Api: Verify Email (POST)



```
POST https://connect.mindcloud.co/v2/universal/apps/emailVerifierApi/actions/verify-email-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Email Verifier Api `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailVerifierApi/actions/verify-email-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailVerifierApi/actions/verify-email-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "name@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to verify. Example: `name@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": "string",
      "domain": "string",
      "email": "ava@example.com",
      "emailSuggested": "ava@example.com",
      "error": "string",
      "event": "string",
      "execution": 1,
      "isComplainer": true,
      "isDisposable": true,
      "isFreeService": true,
      "isGibberish": true,
      "isOffensive": true,
      "isRoleAccount": true,
      "mailbox": "string",
      "mxIp": "string",
      "mxLocation": "string",
      "possibleSpamtrap": true,
      "remaining": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | string |  |
| `domain` | string |  |
| `email` | string |  |
| `emailSuggested` | string |  |
| `error` | string |  |
| `event` | string |  |
| `execution` | number |  |
| `isComplainer` | boolean |  |
| `isDisposable` | boolean |  |
| `isFreeService` | boolean |  |
| `isGibberish` | boolean |  |
| `isOffensive` | boolean |  |
| `isRoleAccount` | boolean |  |
| `mailbox` | string |  |
| `mxIp` | string |  |
| `mxLocation` | string |  |
| `possibleSpamtrap` | boolean |  |
| `remaining` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Email Verifier Api API, this operation is `POST /v2/` (base URL `https://emailverifierapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-post.md) for the provider-specific parameters and requirements.

