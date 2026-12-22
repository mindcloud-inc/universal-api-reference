# HITL Platform: Update Loop



```
POST https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/update-loop/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HITL Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/update-loop/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/update-loop/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Updated loop description. |
| `icon` | string | no | Updated loop icon name. |
| `id` | string | yes | The unique identifier of the loop. |
| `name` | string | no | Updated loop name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "loop": {
        "created_at": "2026-05-07T12:00:00.000Z",
        "creator_id": "string",
        "description": "string",
        "icon": "string",
        "id": "string",
        "member_count": 1,
        "members": [
          {
            "email": "ava@example.com",
            "joined_at": "2026-05-07T12:00:00.000Z",
            "status": "string",
            "user_id": "string"
          }
        ],
        "name": "Ava Chen",
        "pending_count": 1,
        "updated_at": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `loop.created_at` | date |  |
| `loop.creator_id` | string |  |
| `loop.description` | string |  |
| `loop.icon` | string |  |
| `loop.id` | string |  |
| `loop.member_count` | number |  |
| `loop.members[].email` | string |  |
| `loop.members[].joined_at` | date |  |
| `loop.members[].status` | string |  |
| `loop.members[].user_id` | string |  |
| `loop.name` | string |  |
| `loop.pending_count` | number |  |
| `loop.updated_at` | date |  |

## Native endpoint

Through the native HITL Platform API, this operation is `PUT /api/loops/:id` (base URL `https://api.hitl.sh/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-loop.md) for the provider-specific parameters and requirements.

