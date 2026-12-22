# Wooxy: Get Message Statistics

Retrieves email message statistics from Wooxy.

```
POST https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/get-message-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wooxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/get-message-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": "5d914c3dd132d5f45a4e3670"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/get-message-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": "5d914c3dd132d5f45a4e3670"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | yes | An array of up to 100 Wooxy message IDs. Example: `5d914c3dd132d5f45a4e3670`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emails": {
        "events": [
          {}
        ],
        "from": {},
        "headers": {},
        "html": "ava@example.com",
        "id": "ava@example.com",
        "status": "ava@example.com",
        "subject": "ava@example.com",
        "text": "ava@example.com",
        "to": {}
      },
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emails` | array<object> |  |
| `emails.events` | array<object> |  |
| `emails.from` | object |  |
| `emails.headers` | object |  |
| `emails.html` | string |  |
| `emails.id` | string |  |
| `emails.status` | string |  |
| `emails.subject` | string |  |
| `emails.text` | string |  |
| `emails.to` | object |  |
| `result` | boolean |  |

## Native endpoint

Through the native Wooxy API, this operation is `POST v3/mailer/info` (base URL `https://api.wooxy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message-statistics.md) for the provider-specific parameters and requirements.

