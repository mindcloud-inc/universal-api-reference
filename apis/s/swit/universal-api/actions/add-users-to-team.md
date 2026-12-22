# Swit: Add Users To Team

Adds users to a team in Swit.

```
POST https://connect.mindcloud.co/v2/universal/apps/swit/actions/add-users-to-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swit/actions/add-users-to-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "userIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swit/actions/add-users-to-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "userIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Target team ID. |
| `userIds[]` | array<string> | yes | List of user IDs to add to the team. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "depth": 1,
      "member_cnt": 1,
      "parent_id": "string",
      "reference": "string",
      "team_id": "string",
      "team_name": "Ava Chen",
      "users": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `depth` | number |  |
| `member_cnt` | number |  |
| `parent_id` | string |  |
| `reference` | string |  |
| `team_id` | string |  |
| `team_name` | string |  |
| `users[]` | array<string> |  |

## Native endpoint

Through the native Swit API, this operation is `POST team.user.add` (base URL `https://openapi.swit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-users-to-team.md) for the provider-specific parameters and requirements.

