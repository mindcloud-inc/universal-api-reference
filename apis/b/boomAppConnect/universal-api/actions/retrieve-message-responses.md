# boomApp Connect: Retrieve Message Responses

Retrieves responses to outbound messages from boomApp Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-message-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a boomApp Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-message-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boomAppConnect/actions/retrieve-message-responses/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `unique_identifier` | string | no | Return responses for outbound messages with this unique_identifier. |
| `custom_parameter` | string | no | Return responses for outbound messages with this custom_parameter. |
| `campaign_name` | string | no | Return responses for outbound messages with this campaign_name. |
| `transaction_id` | string | no | Return responses for this outbound transaction ID. |
| `ignore_previous` | boolean | no | Exclude previously retrieved responses. |
| `mark_as_read` | boolean | no | Mark retrieved responses as read. |
| `conversationId` | string | no | Return responses for a conversation thread. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "message": "string",
      "replies": {
        "campaignName": "Ava Chen",
        "conversationId": "string",
        "customParameter": "string",
        "from": "string",
        "isNew": true,
        "responseContent": "string",
        "responseDate": "string",
        "responseId": "string",
        "transactionDate": "string",
        "transactionId": "string"
      },
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasMore` | boolean | Whether more pages are available. |
| `message` | string | Response message. |
| `replies` | array<object> | Message replies returned for outbound messages. |
| `replies.campaignName` | string | Campaign name. |
| `replies.conversationId` | string | Conversation thread ID. |
| `replies.customParameter` | string | Custom reference value. |
| `replies.from` | string | Sender number or address. |
| `replies.isNew` | boolean | Whether the response is new. |
| `replies.responseContent` | string | Reply content. |
| `replies.responseDate` | string | Response date. |
| `replies.responseId` | string | Response ID. |
| `replies.transactionDate` | string | Original transaction date. |
| `replies.transactionId` | string | Outbound transaction ID. |
| `status` | number | Response status code. |

## Native endpoint

Through the native boomApp Connect API, this operation is `GET /v1/get_responses` (base URL `https://direct-api.apps.boomcomms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-message-responses.md) for the provider-specific parameters and requirements.

