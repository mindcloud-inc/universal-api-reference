# Range: List Teams

List workspace teams with optional archived and following filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/range/actions/list-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Range `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/range/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/range/actions/list-teams/run', {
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
| `includeArchived` | boolean | no | Whether to include archived teams. |
| `includeFollowing` | boolean | no | Whether to include followed teams. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "relatedTeams": [
        {}
      ],
      "teams": [
        {}
      ],
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `relatedTeams` | array<object> |  |
| `teams` | array<object> |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Range API, this operation is `GET /v1/teams` (base URL `https://api.range.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-teams.md) for the provider-specific parameters and requirements.

