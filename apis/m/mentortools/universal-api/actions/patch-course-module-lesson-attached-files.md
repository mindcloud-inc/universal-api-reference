# Mentortools: Patch Course Module Lesson Attached Files

Updates lesson attached files in Mentortools, creating new ones when needed.

```
POST https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/patch-course-module-lesson-attached-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mentortools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/patch-course-module-lesson-attached-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lessonId": 1,
    "attachedFiles[].order": 1,
    "attachedFiles[].fileId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/patch-course-module-lesson-attached-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lessonId": 1,
      "attachedFiles[].order": 1,
      "attachedFiles[].fileId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lessonId` | number | yes | The lesson ID. |
| `attachedFiles[].id` | number | no |  |
| `attachedFiles[].order` | number | yes |  |
| `attachedFiles[].fileId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "done": true,
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `done` | boolean |  |
| `result` | boolean |  |

## Native endpoint

Through the native Mentortools API, this operation is `PATCH /courses/v1/lessons/:lesson_id/attached_files` (base URL `https://app.mentortools.com/public_api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/patch-course-module-lesson-attached-files.md) for the provider-specific parameters and requirements.

