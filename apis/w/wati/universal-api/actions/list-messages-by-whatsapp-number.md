# Wati: List Messages by WhatsApp Number

Retrieves message history for a WhatsApp number from Wati.

```
POST https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-messages-by-whatsapp-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wati `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-messages-by-whatsapp-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "whatsappNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wati/actions/list-messages-by-whatsapp-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "whatsappNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `whatsappNumber` | string | yes | WhatsApp phone number whose messages should be retrieved. |
| `pageSize` | number | no | Number of messages to return per page. Default: `10`. |
| `pageNumber` | number | no | Page number to return. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedId": "string",
      "conversationId": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "eventDescription": "string",
      "eventType": "string",
      "failedDetail": "string",
      "finalText": "string",
      "id": "string",
      "operatorName": "Ava Chen",
      "owner": true,
      "statusString": "string",
      "text": "string",
      "ticketId": "string",
      "timestamp": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedId` | string | Assigned operator identifier when present. |
| `conversationId` | string | Conversation identifier. |
| `created` | date | When the message or event was created. |
| `eventDescription` | string | Event description when the row is a broadcast or non-message event. |
| `eventType` | string | Normalized event type returned by Wati. |
| `failedDetail` | string | Failure detail when the provider returns one. |
| `finalText` | string | Rendered final text for broadcast/template events. |
| `id` | string | Wati message or event identifier. |
| `operatorName` | string | Assigned operator name when present. |
| `owner` | boolean | Whether the message was sent by the connected account. |
| `statusString` | string | Delivery or event status. |
| `text` | string | Message text when the row is a standard message. |
| `ticketId` | string | Conversation ticket identifier. |
| `timestamp` | string | Provider message timestamp when present. |
| `type` | string | Underlying Wati message type when present. |

## Native endpoint

Through the native Wati API, this operation is `GET /api/v1/getMessages/:whatsappNumber` (base URL `{{credentials.apiEndpointUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-messages-by-whatsapp-number.md) for the provider-specific parameters and requirements.

