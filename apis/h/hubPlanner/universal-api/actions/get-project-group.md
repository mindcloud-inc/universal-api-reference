# Hub Planner: Get Project Group

Retrieves a project group from Hub Planner.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/get-project-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hub Planner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/get-project-group/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/get-project-group/run', {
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
| `id` | string | yes | Hub Planner project group ID from the _id field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "groupType": "string",
      "metadata": "string",
      "name": "Ava Chen",
      "optional": true,
      "parentGroupId": "string",
      "projects": [
        "string"
      ],
      "resources": [
        "string"
      ],
      "updatedDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `createdDate` | date |  |
| `groupType` | string |  |
| `metadata` | string |  |
| `name` | string |  |
| `optional` | boolean |  |
| `parentGroupId` | string |  |
| `projects` | array<string> |  |
| `resources` | array<string> |  |
| `updatedDate` | date |  |

## Native endpoint

Through the native Hub Planner API, this operation is `GET /projectgroup/:id` (base URL `https://api.hubplanner.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-group.md) for the provider-specific parameters and requirements.

