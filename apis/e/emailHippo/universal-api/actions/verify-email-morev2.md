# Email Hippo: Verify Email (MORE V2)

Verifies an email address with Email Hippo MORE V2.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/verify-email-morev2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Email Hippo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/verify-email-morev2/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/verify-email-morev2/run', {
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
| `emailAddress` | string | yes | The email address to verify. Example: `name@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "disposable": true,
      "domain": "string",
      "duration": 1,
      "email": "ava@example.com",
      "free": true,
      "mailServerLocation": "string",
      "reason": "string",
      "result": "string",
      "role": true,
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `disposable` | boolean |  |
| `domain` | string |  |
| `duration` | number |  |
| `email` | string |  |
| `free` | boolean |  |
| `mailServerLocation` | string |  |
| `reason` | string |  |
| `result` | string |  |
| `role` | boolean |  |
| `user` | string |  |

## Native endpoint

Through the native Email Hippo API, this operation is `GET https://api1.27hub.com/api/emh/a/v2?k={{credentials.apiKey}}&e=:emailAddress` (base URL `https://api.hippoapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email-morev2.md) for the provider-specific parameters and requirements.

