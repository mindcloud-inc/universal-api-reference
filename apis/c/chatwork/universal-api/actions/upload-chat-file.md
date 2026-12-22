# Chatwork: Upload Chat File



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/upload-chat-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/upload-chat-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "123456789",
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/upload-chat-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "123456789",
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | number | yes | Room ID. Example: `123456789`. |
| `file` | file | yes | File to upload. Chatwork accepts files up to 5 MB. |
| `message` | string | no | Message text attached to the uploaded file. Example: `Hello Chatwork!`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fileId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fileId` | number |  |

## Native endpoint

Through the native Chatwork API, this operation is `POST /rooms/:room_id/files` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-chat-file.md) for the provider-specific parameters and requirements.

