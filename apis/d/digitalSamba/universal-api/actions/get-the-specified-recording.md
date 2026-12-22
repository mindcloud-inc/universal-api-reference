# Digital Samba: Get the specified recording

Retrieves a recording from Digital Samba.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-the-specified-recording/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Samba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-the-specified-recording/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recording": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-the-specified-recording/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recording": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recording` | string | yes | Recording path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "duration": 1,
      "externalRoomId": "string",
      "friendlyUrl": "https://example.com",
      "id": "string",
      "name": "Ava Chen",
      "participantExternalId": "string",
      "participantId": "string",
      "participantName": "Ava Chen",
      "privacy": "string",
      "roomId": "string",
      "roomIsDeleted": true,
      "sessionId": "string",
      "status": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `duration` | number |  |
| `externalRoomId` | string |  |
| `friendlyUrl` | string |  |
| `id` | string |  |
| `name` | string |  |
| `participantExternalId` | string |  |
| `participantId` | string |  |
| `participantName` | string |  |
| `privacy` | string |  |
| `roomId` | string |  |
| `roomIsDeleted` | boolean |  |
| `sessionId` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Digital Samba API, this operation is `GET /recordings/:recording` (base URL `https://api.digitalsamba.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-the-specified-recording.md) for the provider-specific parameters and requirements.

