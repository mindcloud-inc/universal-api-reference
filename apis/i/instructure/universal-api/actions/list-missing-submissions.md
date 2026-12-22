# Instructure: List Missing Submissions

Retrieves missing submissions from Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/list-missing-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/list-missing-submissions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/list-missing-submissions/run', {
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
      "courseId": 1,
      "dueAt": "string",
      "htmlUrl": "https://example.com",
      "id": 1,
      "name": "Ava Chen",
      "pointsPossible": 1,
      "submittedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `courseId` | number |  |
| `dueAt` | string |  |
| `htmlUrl` | string |  |
| `id` | number |  |
| `name` | string |  |
| `pointsPossible` | number |  |
| `submittedAt` | string |  |

## Native endpoint

Through the native Instructure API, this operation is `GET /users/self/missing_submissions` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-missing-submissions.md) for the provider-specific parameters and requirements.

