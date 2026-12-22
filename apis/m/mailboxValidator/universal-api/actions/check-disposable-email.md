# MailboxValidator: Check Disposable Email



```
POST https://connect.mindcloud.co/v2/universal/apps/mailboxValidator/actions/check-disposable-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailboxValidator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailboxValidator/actions/check-disposable-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailboxValidator/actions/check-disposable-email/run', {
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
| `email` | string | yes | Email address to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsAvailable": 1,
      "emailAddress": "ava@example.com",
      "isDisposable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsAvailable` | number |  |
| `emailAddress` | string |  |
| `isDisposable` | boolean |  |

## Native endpoint

Through the native MailboxValidator API, this operation is `GET /v2/email/disposable` (base URL `https://api.mailboxvalidator.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-disposable-email.md) for the provider-specific parameters and requirements.

