# Timetoreply: List Teams



```
POST https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetoreply `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-teams/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/list-teams/run', {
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
| `includeEmails` | boolean | no | Include team email addresses in the response. |
| `search` | string | no | Filter teams by a search term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agents_count": 1,
      "company_id": 1,
      "created_at": "string",
      "first_reply_time_goal": 1,
      "id": 1,
      "model_type": "string",
      "name": "Ava Chen",
      "overall_reply_time_goal": 1,
      "time_to_close_goal": 1,
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agents_count` | number |  |
| `company_id` | number |  |
| `created_at` | string |  |
| `first_reply_time_goal` | number |  |
| `id` | number |  |
| `model_type` | string |  |
| `name` | string |  |
| `overall_reply_time_goal` | number |  |
| `time_to_close_goal` | number |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Timetoreply API, this operation is `GET /api/entities/teams` (base URL `https://portal.timetoreply.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-teams.md) for the provider-specific parameters and requirements.

