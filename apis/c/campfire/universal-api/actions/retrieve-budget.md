# Campfire: Retrieve Budget

Retrieves a budget from Campfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-budget/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-budget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-budget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The budget ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "breakdown_type": "string",
      "cadence": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customer": 1,
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "department": 1,
      "department_name": "Ava Chen",
      "description": "string",
      "end_date": "2026-05-07T12:00:00.000Z",
      "entity": 1,
      "entity_name": "Ava Chen",
      "id": 1,
      "is_deleted": true,
      "last_modified_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "periods": 1,
      "prior_end_date": "string",
      "prior_start_date": "string",
      "start_date": "2026-05-07T12:00:00.000Z",
      "tags": [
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
| `breakdown_type` | string |  |
| `cadence` | string |  |
| `created_at` | date |  |
| `currency` | string |  |
| `customer` | number |  |
| `deleted_at` | date |  |
| `department` | number |  |
| `department_name` | string |  |
| `description` | string |  |
| `end_date` | date |  |
| `entity` | number |  |
| `entity_name` | string |  |
| `id` | number |  |
| `is_deleted` | boolean |  |
| `last_modified_at` | date |  |
| `name` | string |  |
| `periods` | number |  |
| `prior_end_date` | string |  |
| `prior_start_date` | string |  |
| `start_date` | date |  |
| `tags` | array<object> |  |

## Native endpoint

Through the native Campfire API, this operation is `GET /coa/api/budgets/:id` (base URL `https://api.meetcampfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-budget.md) for the provider-specific parameters and requirements.

