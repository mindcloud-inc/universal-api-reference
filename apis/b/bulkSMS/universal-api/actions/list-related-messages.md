# BulkSMS: List Related Messages

Retrieves received messages related to a sent BulkSMS message.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/list-related-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BulkSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/list-related-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/list-related-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The sent message ID whose related received replies should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "from": "string",
      "id": "string",
      "relatedSentMessageId": "string",
      "status": {},
      "to": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string |  |
| `from` | string |  |
| `id` | string |  |
| `relatedSentMessageId` | string |  |
| `status` | object |  |
| `to` | string |  |
| `type` | string |  |

## Native endpoint

Through the native BulkSMS API, this operation is `GET /messages/:id/relatedReceivedMessages` (base URL `https://api.bulksms.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-related-messages.md) for the provider-specific parameters and requirements.

