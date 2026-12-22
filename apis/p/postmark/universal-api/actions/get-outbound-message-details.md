# Postmark: Get Outbound Message Details

Retrieves outbound message details from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-outbound-message-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-outbound-message-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-outbound-message-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | The Postmark outbound message ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "From": "string",
      "HtmlBody": "string",
      "MessageEvents": [
        [
          {}
        ]
      ],
      "MessageID": "string",
      "ReceivedAt": "2026-05-07T12:00:00.000Z",
      "Recipients": [
        [
          "string"
        ]
      ],
      "Status": "string",
      "Subject": "string",
      "TextBody": "string",
      "To": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `From` | string |  |
| `HtmlBody` | string |  |
| `MessageEvents[]` | array<object> |  |
| `MessageID` | string |  |
| `ReceivedAt` | date |  |
| `Recipients[]` | array<string> |  |
| `Status` | string |  |
| `Subject` | string |  |
| `TextBody` | string |  |
| `To[]` | array<object> |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /messages/outbound/:messageId/details` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-outbound-message-details.md) for the provider-specific parameters and requirements.

