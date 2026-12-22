# Let's Calendar: List Senders

Retrieves sender emails from Let's Calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-senders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Let's Calendar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-senders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-senders/run', {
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
      "senderEmails": [
        {
          "email": "ava@example.com",
          "id": 1,
          "name": "ava@example.com",
          "providerName": "ava@example.com",
          "replyTo": "ava@example.com"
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
| `senderEmails[].email` | string |  |
| `senderEmails[].id` | number |  |
| `senderEmails[].name` | string |  |
| `senderEmails[].providerName` | string |  |
| `senderEmails[].replyTo` | string |  |

## Native endpoint

Through the native Let's Calendar API, this operation is `GET sender-emails` (base URL `https://panel.letscalendar.com/api/lc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-senders.md) for the provider-specific parameters and requirements.

