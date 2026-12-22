# Instructure: Create Planner Override

Creates a new planner override in Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/create-planner-override/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/create-planner-override/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "plannableId": "string",
    "plannableType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/create-planner-override/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "plannableId": "string",
      "plannableType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dismissed` | string | no | Whether the plannable item is dismissed. |
| `markedComplete` | string | no | Whether the plannable item is marked complete. |
| `plannableId` | string | yes | The ID of the plannable object. |
| `plannableType` | string | yes | The type of object being overridden, such as PlannerNote. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignment_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "dismissed": true,
      "id": 1,
      "marked_complete": true,
      "plannable_id": 1,
      "plannable_type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "user_id": 1,
      "workflow_state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignment_id` | number |  |
| `created_at` | date |  |
| `deleted_at` | date |  |
| `dismissed` | boolean |  |
| `id` | number |  |
| `marked_complete` | boolean |  |
| `plannable_id` | number |  |
| `plannable_type` | string |  |
| `updated_at` | date |  |
| `user_id` | number |  |
| `workflow_state` | string |  |

## Native endpoint

Through the native Instructure API, this operation is `POST /planner/overrides` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-planner-override.md) for the provider-specific parameters and requirements.

