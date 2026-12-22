# Harpoon: List Projects

Retrieves projects from Harpoon.

```
POST https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harpoon `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harpoon/actions/list-projects/run', {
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
| `select` | string | no | If present, returns simplified data for dropdowns. |
| `status` | string | no | Filter by project status. |
| `type` | string | no | Filter by project type. |
| `clientId` | number | no | Filter by client ID. |
| `search` | string | no | Search projects by name, type, status, or client. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actual_rate": 1,
      "budget": 1,
      "budget_remaining": 1,
      "budget_reset": "string",
      "budget_used": 1,
      "client": {},
      "client_id": 1,
      "collected": 1,
      "cost": 1,
      "end": "string",
      "end_date": "2026-05-07T12:00:00.000Z",
      "hours": 1,
      "hours_budget": "string",
      "hours_budget_percentage": 1,
      "hours_recorded": "string",
      "id": 1,
      "name": "Ava Chen",
      "profit": 1,
      "start": "string",
      "start_date": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "team_id": 1,
      "total_hours_recorded": 1,
      "track_unbilled_fixed_expected_revenue": true,
      "track_unbilled_hours_expected_revenue": true,
      "type": "string",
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
| `actual_rate` | number |  |
| `budget` | number |  |
| `budget_remaining` | number |  |
| `budget_reset` | string |  |
| `budget_used` | number |  |
| `client` | object |  |
| `client_id` | number |  |
| `collected` | number |  |
| `cost` | number |  |
| `end` | string |  |
| `end_date` | date |  |
| `hours` | number |  |
| `hours_budget` | string |  |
| `hours_budget_percentage` | number |  |
| `hours_recorded` | string |  |
| `id` | number |  |
| `name` | string |  |
| `profit` | number |  |
| `start` | string |  |
| `start_date` | date |  |
| `status` | string |  |
| `team_id` | number |  |
| `total_hours_recorded` | number |  |
| `track_unbilled_fixed_expected_revenue` | boolean |  |
| `track_unbilled_hours_expected_revenue` | boolean |  |
| `type` | string |  |
| `users` | array<object> |  |

## Native endpoint

Through the native Harpoon API, this operation is `GET /projects` (base URL `https://app.harpoonapp.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

