# EducateMe: Remove Learner from Course

Removes a learner from a course in EducateMe.

```
POST https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/remove-learner-from-course/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EducateMe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/remove-learner-from-course/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": "cmnf0ayr5njie0874ac32t9st",
    "email": "codex.learner.one.20260331@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/remove-learner-from-course/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": "cmnf0ayr5njie0874ac32t9st",
      "email": "codex.learner.one.20260331@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseId` | string | yes | Course ID. Example: `cmnf0ayr5njie0874ac32t9st`. |
| `email` | string | yes | Learner email. Example: `codex.learner.one.20260331@example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the learner was removed from the course successfully. |

## Native endpoint

Through the native EducateMe API, this operation is `POST /courses/:courseId/students/unassign` (base URL `https://api.educate-me.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-learner-from-course.md) for the provider-specific parameters and requirements.

