# MailSlurp Email Plugin: Wait For Matching Emails

Waits for MailSlurp emails that match the given filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/wait-for-matching-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailSlurp Email Plugin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/wait-for-matching-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailSlurpEmailPlugin/actions/wait-for-matching-emails/run', {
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
      "": [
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
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].createdAt` | string |  |
| `[].from` | string |  |
| `[].id` | string |  |
| `[].inboxId` | string |  |
| `[].read` | boolean |  |
| `[].subject` | string |  |
| `[].to` | array<string> |  |

## Native endpoint

Through the native MailSlurp Email Plugin API, this operation is `POST /waitForMatchingEmails` (base URL `https://api.mailslurp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/wait-for-matching-emails.md) for the provider-specific parameters and requirements.

