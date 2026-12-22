# Maildrip: Send a test mail for an instant email



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/send-a-test-mail-for-an-instant-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/send-a-test-mail-for-an-instant-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/send-a-test-mail-for-an-instant-email/run', {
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
      "invalidEmails": [
        "ava@example.com"
      ],
      "message": "string",
      "sentTo": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invalidEmails` | array<string> |  |
| `message` | string |  |
| `sentTo` | array<string> |  |

## Native endpoint

Through the native Maildrip API, this operation is `POST /api/v1/instant-emails/send-test-mail` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-a-test-mail-for-an-instant-email.md) for the provider-specific parameters and requirements.

