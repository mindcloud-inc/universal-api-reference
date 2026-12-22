# Reply: Get Email Accounts



```
POST https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-email-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-email-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-email-accounts/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "emailAddress": "ava@example.com",
      "id": 1,
      "senderName": "Ava Chen",
      "signature": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddress` | string | Connected mailbox address. |
| `id` | number | Reply email account identifier. |
| `senderName` | string | Sender display name. |
| `signature` | string | Configured signature text. |

## Native endpoint

Through the native Reply API, this operation is `GET /v1/emailAccounts` (base URL `https://api.reply.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-accounts.md) for the provider-specific parameters and requirements.

