# Teach 'n Go: List Lessons

Retrieves lessons from a Teach 'n Go course.

```
POST https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-lessons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teach 'n Go `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-lessons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/list-lessons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseId` | string | yes | The Teach 'n Go course ID to load lessons for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classroom": "string",
      "courseId": 1,
      "courseTitle": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "endTime": "string",
      "id": 1,
      "isPostpone": true,
      "lessonEndDate": "string",
      "lessonStartDate": "string",
      "startTime": "string",
      "teachers": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classroom` | string |  |
| `courseId` | number |  |
| `courseTitle` | string |  |
| `date` | date |  |
| `endTime` | string |  |
| `id` | number |  |
| `isPostpone` | boolean |  |
| `lessonEndDate` | string |  |
| `lessonStartDate` | string |  |
| `startTime` | string |  |
| `teachers` | string |  |

## Native endpoint

Through the native Teach 'n Go API, this operation is `POST /globalApis/lesson_list/:course_id` (base URL `https://app.teachngo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lessons.md) for the provider-specific parameters and requirements.

