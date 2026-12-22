# Heymarket SMS: Get Conversation Message History



```
POST https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-conversation-message-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Heymarket SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-conversation-message-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "15555550123",
    "inboxId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heymarketSMS/actions/get-conversation-message-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "15555550123",
      "inboxId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneNumber` | string | yes | Target phone number in E.164 format without the plus sign. Example: `15555550123`. |
| `inboxId` | number | yes | Unique identifier of the inbox. |
| `timestamp` | number | no | Latest time to search as a Unix timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "conversation": {},
      "date": "2026-05-07T12:00:00.000Z",
      "hidden": true,
      "id": 1,
      "local_id": "string",
      "raw_error": "string",
      "status": "string",
      "super": 1,
      "target": "string",
      "target_errors": {},
      "text": "string",
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "user": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `conversation` | object |  |
| `date` | date |  |
| `hidden` | boolean |  |
| `id` | number |  |
| `local_id` | string |  |
| `raw_error` | string |  |
| `status` | string |  |
| `super` | number |  |
| `target` | string |  |
| `target_errors` | object |  |
| `text` | string |  |
| `type` | string |  |
| `updated` | date |  |
| `user` | number |  |

## Native endpoint

Through the native Heymarket SMS API, this operation is `GET /v1/messages` (base URL `https://api.heymarket.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation-message-history.md) for the provider-specific parameters and requirements.

