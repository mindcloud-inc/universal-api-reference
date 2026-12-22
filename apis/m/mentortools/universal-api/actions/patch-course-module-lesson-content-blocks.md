# Mentortools: Patch Course Module Lesson Content Blocks

Updates lesson content blocks in Mentortools, creating new ones when needed.

```
POST https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/patch-course-module-lesson-content-blocks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mentortools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/patch-course-module-lesson-content-blocks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lessonId": 1,
    "contentBlocks[].blockType": "string",
    "contentBlocks[].order": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/patch-course-module-lesson-content-blocks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lessonId": 1,
      "contentBlocks[].blockType": "string",
      "contentBlocks[].order": 1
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
| `contentBlocks[].id` | number | no |  |
| `contentBlocks[].blockType` | string | yes |  |
| `contentBlocks[].order` | number | yes |  |
| `contentBlocks[].isExpanded` | boolean | no |  |
| `contentBlocks[].content.payload` | string | no |  |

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

Through the native Mentortools API, this operation is `PATCH /courses/v1/lessons/:lesson_id/content_blocks` (base URL `https://app.mentortools.com/public_api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/patch-course-module-lesson-content-blocks.md) for the provider-specific parameters and requirements.

