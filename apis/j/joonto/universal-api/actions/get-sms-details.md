# Joonto: Get SMS Details



```
POST https://connect.mindcloud.co/v2/universal/apps/joonto/actions/get-sms-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Joonto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joonto/actions/get-sms-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joonto/actions/get-sms-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callerName": "Ava Chen",
      "conversationId": 1,
      "dateCreated": "string",
      "direction": "string",
      "from": "string",
      "fromPretty": "string",
      "id": 1,
      "isAttachmentAudio": true,
      "isAttachmentImage": true,
      "isAttachmentUnsupported": true,
      "isAttachmentVideo": true,
      "mediaUrl": "https://example.com",
      "message": "string",
      "messageType": "string",
      "price": 1,
      "sentTime": "string",
      "sid": "string",
      "to": "string",
      "toPretty": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callerName` | string |  |
| `conversationId` | number |  |
| `dateCreated` | string |  |
| `direction` | string |  |
| `from` | string |  |
| `fromPretty` | string |  |
| `id` | number |  |
| `isAttachmentAudio` | boolean |  |
| `isAttachmentImage` | boolean |  |
| `isAttachmentUnsupported` | boolean |  |
| `isAttachmentVideo` | boolean |  |
| `mediaUrl` | string |  |
| `message` | string |  |
| `messageType` | string |  |
| `price` | number |  |
| `sentTime` | string |  |
| `sid` | string |  |
| `to` | string |  |
| `toPretty` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Joonto API, this operation is `GET /api/SMS/Get/:id` (base URL `https://api.joonto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-details.md) for the provider-specific parameters and requirements.

