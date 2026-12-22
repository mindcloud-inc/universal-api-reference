# Innform: List Assignments

Retrieves assignments from Innform.

```
POST https://connect.mindcloud.co/v2/universal/apps/innform/actions/list-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Innform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/innform/actions/list-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/innform/actions/list-assignments/run', {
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
| `status` | string | no | Optional assignment status filter. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedAt": "2026-05-07T12:00:00.000Z",
      "completedAt": "2026-05-07T12:00:00.000Z",
      "course": {},
      "dueDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "result": 1,
      "score": 1,
      "status": "string",
      "url": "https://example.com",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedAt` | date | When the assignment was created. |
| `completedAt` | date | When the assignment was completed. |
| `course` | object | Assigned training item summary. |
| `dueDate` | date | Assignment due date. |
| `id` | string | Assignment ID. |
| `result` | number | Assignment result percentage. |
| `score` | number | Assignment score. |
| `status` | string | Assignment status. |
| `url` | string | Innform tracking URL. |
| `user` | object | Assigned user summary. |

## Native endpoint

Through the native Innform API, this operation is `GET /assignments` (base URL `https://api.innform.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assignments.md) for the provider-specific parameters and requirements.

