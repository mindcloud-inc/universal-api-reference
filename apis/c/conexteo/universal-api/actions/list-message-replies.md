# Conexteo: List Message Replies

Finds message replies in Conexteo.

```
POST https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-message-replies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conexteo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-message-replies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-message-replies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "content": "string",
      "credits_required": 1,
      "id": 1,
      "message_type": {},
      "recipients_count": 1,
      "scheduledate": "2026-05-07T12:00:00.000Z",
      "scheduletime": "string",
      "scheduletimestamp": "2026-05-07T12:00:00.000Z",
      "sender": "string",
      "shorturl_mode": {},
      "shorturl_url": "https://example.com",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Reply content. |
| `credits_required` | number | Credits required for the related message. |
| `id` | number | Reply identifier. |
| `message_type` | object | Provider message-type payload. |
| `recipients_count` | number | Recipient count. |
| `scheduledate` | date | Scheduled send date. |
| `scheduletime` | string | Scheduled send time in HH:MM:SS format. |
| `scheduletimestamp` | date | Scheduled send timestamp. |
| `sender` | string | Sender value associated with the reply. |
| `shorturl_mode` | object | Short URL mode payload. |
| `shorturl_url` | string | Short URL target. |
| `state` | string | Provider reply state. |

## Native endpoint

Through the native Conexteo API, this operation is `GET /messages/replies` (base URL `https://api.conexteo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-message-replies.md) for the provider-specific parameters and requirements.

