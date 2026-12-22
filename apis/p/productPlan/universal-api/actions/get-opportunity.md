# ProductPlan: Get Opportunity

Retrieves an opportunity from ProductPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-opportunity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-opportunity/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-opportunity/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bar_ids": [
        1
      ],
      "bars_count": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "idea_ids": [
        1
      ],
      "ideas_count": 1,
      "location_status": "string",
      "objective_ids": [
        1
      ],
      "problem_statement": "string",
      "team_ids": [
        1
      ],
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": 1,
      "workflow_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bar_ids` | array<number> |  |
| `bars_count` | number |  |
| `created_at` | date |  |
| `description` | string |  |
| `id` | number |  |
| `idea_ids` | array<number> |  |
| `ideas_count` | number |  |
| `location_status` | string |  |
| `objective_ids` | array<number> |  |
| `problem_statement` | string |  |
| `team_ids` | array<number> |  |
| `updated_at` | date |  |
| `user_id` | number |  |
| `workflow_status` | string |  |

## Native endpoint

Through the native ProductPlan API, this operation is `GET /discovery/opportunities/:id` (base URL `https://app.productplan.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-opportunity.md) for the provider-specific parameters and requirements.

