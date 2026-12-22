# MailerCheck: Get Async Email Result

Retrieves an asynchronous email verification result from MailerCheck.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/get-async-email-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/get-async-email-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "verificationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/get-async-email-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "verificationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `verificationId` | string | yes | Async verification identifier returned by Verify Single Email Async. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "result": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `result` | string |  |
| `state` | string |  |

## Native endpoint

Through the native MailerCheck API, this operation is `GET /check/single-async/:verification_id` (base URL `https://app.mailercheck.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-async-email-result.md) for the provider-specific parameters and requirements.

