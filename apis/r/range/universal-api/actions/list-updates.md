# Range: List Updates

List updates with optional target, teammate, and time filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/range/actions/list-updates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Range `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/range/actions/list-updates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/range/actions/list-updates/run', {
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
| `after` | string | no | Only fetch updates after this ISO8601 time. |
| `ascending` | boolean | no | Whether to order oldest first. |
| `before` | string | no | Only fetch updates before this ISO8601 time. |
| `count` | number | no | Limit the number of updates returned. |
| `forUserId` | string | no | Fetch updates from a user's teammates. |
| `includeChildTeams` | boolean | no | Whether to include descendant-team updates. |
| `includeRefs` | boolean | no | Whether to return snippets, attachments, and users. |
| `targetId` | string | no | User, team, or organization target ID. |
| `useClientOffset` | boolean | no | Whether to localize update time to the author's calendar day. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "pagination": {},
      "snippets": [
        {}
      ],
      "updates": [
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
| `attachments` | array<object> |  |
| `pagination` | object |  |
| `snippets` | array<object> |  |
| `updates` | array<object> |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Range API, this operation is `GET /v1/updates` (base URL `https://api.range.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-updates.md) for the provider-specific parameters and requirements.

