# ProductPlan: Get Launch

Retrieves a launch from ProductPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-launch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-launch/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-launch/run', {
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
      "checklist_section_ids": [
        1
      ],
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "launch_date": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "progress": 1,
      "status": "string",
      "task_ids": [
        1
      ],
      "team_ids": [
        1
      ],
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bar_ids` | array<number> |  |
| `checklist_section_ids` | array<number> |  |
| `created_at` | date |  |
| `description` | string |  |
| `id` | number |  |
| `launch_date` | date |  |
| `name` | string |  |
| `progress` | number |  |
| `status` | string |  |
| `task_ids` | array<number> |  |
| `team_ids` | array<number> |  |
| `updated_at` | date |  |
| `user_id` | number |  |

## Native endpoint

Through the native ProductPlan API, this operation is `GET /launches/:id` (base URL `https://app.productplan.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-launch.md) for the provider-specific parameters and requirements.

