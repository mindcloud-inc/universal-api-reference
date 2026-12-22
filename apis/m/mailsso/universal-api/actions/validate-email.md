# mails.so: Validate Email

Retrieves email validation results from mails.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailsso/actions/validate-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mails.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailsso/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "user@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailsso/actions/validate-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "user@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to validate Example: `user@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "didYouMean": "string",
      "domain": "string",
      "email": "ava@example.com",
      "id": "string",
      "isDisposable": true,
      "isFree": true,
      "isvDomain": true,
      "isvFormat": true,
      "isvMx": true,
      "isvNoblock": true,
      "isvNocatchall": true,
      "isvNogeneric": true,
      "mxRecord": "string",
      "provider": "string",
      "reason": "string",
      "result": "string",
      "score": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `didYouMean` | string |  |
| `domain` | string |  |
| `email` | string |  |
| `id` | string |  |
| `isDisposable` | boolean |  |
| `isFree` | boolean |  |
| `isvDomain` | boolean |  |
| `isvFormat` | boolean |  |
| `isvMx` | boolean |  |
| `isvNoblock` | boolean |  |
| `isvNocatchall` | boolean |  |
| `isvNogeneric` | boolean |  |
| `mxRecord` | string |  |
| `provider` | string |  |
| `reason` | string |  |
| `result` | string |  |
| `score` | number |  |
| `username` | string |  |

## Native endpoint

Through the native mails.so API, this operation is `GET /validate` (base URL `https://api.mails.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email.md) for the provider-specific parameters and requirements.

