# Liveblocks: Upsert Room

Updates a room in Liveblocks, or creates it if missing.

```
POST https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/upsert-room/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Liveblocks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/upsert-room/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/upsert-room/run', {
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
| `roomId` | string | no | ID of the room. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "defaultAccesses": [
        "string"
      ],
      "groupsAccesses": {},
      "id": "string",
      "lastConnectionAt": "string",
      "metadata": {},
      "type": "string",
      "usersAccesses": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `defaultAccesses` | array<string> |  |
| `groupsAccesses` | object |  |
| `id` | string |  |
| `lastConnectionAt` | string |  |
| `metadata` | object |  |
| `type` | string |  |
| `usersAccesses` | object |  |

## Native endpoint

Through the native Liveblocks API, this operation is `POST /rooms/:roomId/upsert` (base URL `https://api.liveblocks.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-room.md) for the provider-specific parameters and requirements.

