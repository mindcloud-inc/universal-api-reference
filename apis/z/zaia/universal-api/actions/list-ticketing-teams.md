# Zaia: List Ticketing Teams

Retrieves ticketing teams from your Zaia workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-ticketing-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zaia `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-ticketing-teams/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-ticketing-teams/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Ticketing team creation timestamp. |
| `description` | string | Ticketing team description. |
| `id` | string | Ticketing team UUID. |
| `name` | string | Ticketing team display name. |
| `updatedAt` | date | Ticketing team update timestamp. |
| `workspaceId` | string | Workspace UUID that owns the ticketing team. |

## Native endpoint

Through the native Zaia API, this operation is `GET /api/v1/ticketing-teams` (base URL `https://api.endless.zaia.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-ticketing-teams.md) for the provider-specific parameters and requirements.

