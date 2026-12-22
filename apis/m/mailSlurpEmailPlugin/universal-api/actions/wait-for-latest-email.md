# MailSlurp Email Plugin: Wait For Latest Email

Retrieves the latest email from MailSlurp, waiting if needed.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/wait-for-latest-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailSlurp Email Plugin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/wait-for-latest-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/wait-for-latest-email/run', {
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
      "createdAt": "string",
      "from": "string",
      "id": "string",
      "inboxId": "string",
      "read": true,
      "subject": "string",
      "to": [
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
| `createdAt` | string |  |
| `from` | string |  |
| `id` | string |  |
| `inboxId` | string |  |
| `read` | boolean |  |
| `subject` | string |  |
| `to` | array<string> |  |

## Native endpoint

Through the native MailSlurp Email Plugin API, this operation is `GET /waitForLatestEmail` (base URL `https://api.mailslurp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/wait-for-latest-email.md) for the provider-specific parameters and requirements.

