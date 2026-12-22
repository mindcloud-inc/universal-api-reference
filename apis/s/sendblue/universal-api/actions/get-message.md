# Sendblue: Get Message

Retrieves a message from Sendblue by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/get-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendblue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/get-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "13bb119a-d6c4-45b9-b8cd-54a6b8be0965"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendblue/actions/get-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "13bb119a-d6c4-45b9-b8cd-54a6b8be0965"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | Message handle or ID. Example: `13bb119a-d6c4-45b9-b8cd-54a6b8be0965`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "accountEmail": "ava@example.com",
        "content": "string",
        "dateSent": "string",
        "dateUpdated": "string",
        "errorCode": {},
        "errorDetail": {},
        "errorMessage": {},
        "errorReason": {},
        "fromNumber": "string",
        "groupDisplayName": {},
        "groupId": "string",
        "isOutbound": true,
        "mediaUrl": "https://example.com",
        "messageHandle": "string",
        "messageType": "string",
        "number": "string",
        "optedOut": true,
        "plan": "string",
        "sendblueNumber": "string",
        "sendStyle": "string",
        "service": "string",
        "status": "string",
        "toNumber": "string",
        "wasDowngraded": {}
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.accountEmail` | string |  |
| `data.content` | string |  |
| `data.dateSent` | string |  |
| `data.dateUpdated` | string |  |
| `data.errorCode` | object |  |
| `data.errorDetail` | object |  |
| `data.errorMessage` | object |  |
| `data.errorReason` | object |  |
| `data.fromNumber` | string |  |
| `data.groupDisplayName` | object |  |
| `data.groupId` | string |  |
| `data.isOutbound` | boolean |  |
| `data.mediaUrl` | string |  |
| `data.messageHandle` | string |  |
| `data.messageType` | string |  |
| `data.number` | string |  |
| `data.optedOut` | boolean |  |
| `data.plan` | string |  |
| `data.sendblueNumber` | string |  |
| `data.sendStyle` | string |  |
| `data.service` | string |  |
| `data.status` | string |  |
| `data.toNumber` | string |  |
| `data.wasDowngraded` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Sendblue API, this operation is `GET /api/v2/messages/:message_id` (base URL `https://api.sendblue.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message.md) for the provider-specific parameters and requirements.

