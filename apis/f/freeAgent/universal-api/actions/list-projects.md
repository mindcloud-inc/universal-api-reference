# FreeAgent: List Projects

Retrieves a list of projects from FreeAgent.

```
POST https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FreeAgent `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/list-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/list-projects/run', {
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
| `contact` | string | no | Filter projects by FreeAgent contact resource URL. |
| `view` | string | no | Filter the project collection by FreeAgent view. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billing_period": "string",
      "budget": 1,
      "budget_units": "string",
      "contact": "string",
      "contact_name": "Ava Chen",
      "created_at": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "hours_per_day": "string",
      "include_unbilled_time_in_profitability": true,
      "name": "Ava Chen",
      "normal_billing_rate": "string",
      "status": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "uses_project_invoice_sequence": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billing_period` | string |  |
| `budget` | number |  |
| `budget_units` | string |  |
| `contact` | string |  |
| `contact_name` | string |  |
| `created_at` | date |  |
| `currency` | string |  |
| `hours_per_day` | string |  |
| `include_unbilled_time_in_profitability` | boolean |  |
| `name` | string |  |
| `normal_billing_rate` | string |  |
| `status` | string |  |
| `updated_at` | date |  |
| `url` | string |  |
| `uses_project_invoice_sequence` | boolean |  |

## Native endpoint

Through the native FreeAgent API, this operation is `GET /projects` (base URL `https://api.freeagent.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

