# SeekTable: Remove Users From Team Group

Removes users from a SeekTable team group.

```
POST https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/remove-users-from-team-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeekTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/remove-users-from-team-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1",
    "groupId": "group1guid",
    "emails[]": [
      "ava@example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/remove-users-from-team-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1",
      "groupId": "group1guid",
      "emails[]": ["ava@example.com"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the user account that owns the team. Example: `1`. |
| `groupId` | string | yes | ID of the team group. Example: `group1guid`. |
| `emails[]` | array<string> | yes | Login emails to remove from the specified team group. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SeekTable API returns.

## Native endpoint

Through the native SeekTable API, this operation is `DELETE /api/account/:id/team/group/:group_id/member` (base URL `https://www.seektable.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-users-from-team-group.md) for the provider-specific parameters and requirements.

