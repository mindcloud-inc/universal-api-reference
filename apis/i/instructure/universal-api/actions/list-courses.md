# Instructure: List Courses

Retrieves courses from Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/list-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/list-courses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/list-courses/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "courseCode": "string",
      "createdAt": "string",
      "defaultView": "string",
      "endAt": "string",
      "id": 1,
      "name": "Ava Chen",
      "startAt": "string",
      "workflowState": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `courseCode` | string |  |
| `createdAt` | string |  |
| `defaultView` | string |  |
| `endAt` | string |  |
| `id` | number |  |
| `name` | string |  |
| `startAt` | string |  |
| `workflowState` | string |  |

## Native endpoint

Through the native Instructure API, this operation is `GET /courses` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-courses.md) for the provider-specific parameters and requirements.

