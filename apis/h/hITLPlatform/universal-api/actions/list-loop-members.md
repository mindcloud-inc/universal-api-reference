# HITL Platform: List Loop Members



```
POST https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/list-loop-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HITL Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/list-loop-members/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hITLPlatform/actions/list-loop-members/run', {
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
| `id` | string | yes | The unique identifier of the loop. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "loop_id": "string",
      "member_count": 1,
      "members": [
        {
          "email": "ava@example.com",
          "joined_at": "2026-05-07T12:00:00.000Z",
          "status": "string",
          "user_id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `loop_id` | string |  |
| `member_count` | number |  |
| `members[].email` | string |  |
| `members[].joined_at` | date |  |
| `members[].status` | string |  |
| `members[].user_id` | string |  |

## Native endpoint

Through the native HITL Platform API, this operation is `GET /api/loops/:id/members` (base URL `https://api.hitl.sh/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-loop-members.md) for the provider-specific parameters and requirements.

