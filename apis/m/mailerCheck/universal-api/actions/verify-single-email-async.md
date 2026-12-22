# MailerCheck: Verify Single Email Async

Creates an asynchronous email verification request in MailerCheck.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/verify-single-email-async/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/verify-single-email-async/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/verify-single-email-async/run', {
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
| `email` | string | yes | Email address to verify asynchronously. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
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
| `state` | string |  |

## Native endpoint

Through the native MailerCheck API, this operation is `POST /check/single-async` (base URL `https://app.mailercheck.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-single-email-async.md) for the provider-specific parameters and requirements.

