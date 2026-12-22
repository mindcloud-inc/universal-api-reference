# Digital Samba: Get all room participants

Retrieves room participants from Digital Samba.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-room-participants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Samba `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-room-participants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "room": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-room-participants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "room": "string"
    },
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
| `room` | string | yes | Room path parameter. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateStart` | string | no | Period start date. Must be a valid date in the format Y-m-d. |
| `dateEnd` | string | no | Period end date. Must be a valid date in the format Y-m-d. |
| `after` | string | no | The UUID of the room or room friendly URL after which records will be returned. |
| `live` | boolean | no | Flag to filter live or archive sessions. |
| `sessionId` | string | no | The UUID of the session to filter participants by specific session. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externalId": "string",
      "friendlyUrl": "https://example.com",
      "id": "string",
      "joinTime": "string",
      "leaveTime": "string",
      "live": true,
      "name": "Ava Chen",
      "role": "string",
      "roomExternalId": "string",
      "roomId": "string",
      "roomIsDeleted": true,
      "sessionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externalId` | string |  |
| `friendlyUrl` | string |  |
| `id` | string |  |
| `joinTime` | string |  |
| `leaveTime` | string |  |
| `live` | boolean |  |
| `name` | string |  |
| `role` | string |  |
| `roomExternalId` | string |  |
| `roomId` | string |  |
| `roomIsDeleted` | boolean |  |
| `sessionId` | string |  |

## Native endpoint

Through the native Digital Samba API, this operation is `GET /rooms/:room/participants` (base URL `https://api.digitalsamba.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-room-participants.md) for the provider-specific parameters and requirements.

