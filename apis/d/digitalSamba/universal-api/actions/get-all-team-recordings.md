# Digital Samba: Get all team recordings

Retrieves team recordings from Digital Samba.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-team-recordings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Samba `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-team-recordings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-team-recordings/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | string | no | The UUID of the room. |
| `sessionId` | string | no | The UUID of the session. |
| `status` | string | no | Status of the recording (IN_PROGRESS, PENDING_CONVERSION, READY). |
| `after` | string | no | The UUID of the recording after which records will be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "externalRoomId": "string",
      "friendlyUrl": "https://example.com",
      "id": "string",
      "name": "Ava Chen",
      "participantExternalId": "string",
      "participantId": "string",
      "participantName": "Ava Chen",
      "privacy": "string",
      "roomId": "string",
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
| `externalRoomId` | string |  |
| `friendlyUrl` | string |  |
| `id` | string |  |
| `name` | string |  |
| `participantExternalId` | string |  |
| `participantId` | string |  |
| `participantName` | string |  |
| `privacy` | string |  |
| `roomId` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Digital Samba API, this operation is `GET /recordings` (base URL `https://api.digitalsamba.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-team-recordings.md) for the provider-specific parameters and requirements.

