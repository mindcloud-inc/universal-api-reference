# Xperiencify: Add Student to Course

Creates a student enrollment in an Xperiencify course.

```
POST https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/add-student-to-course/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xperiencify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/add-student-to-course/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "studentEmail": "ava@example.com",
    "firstName": "Ava",
    "courseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/add-student-to-course/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "studentEmail": "ava@example.com",
      "firstName": "Ava",
      "courseId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `studentEmail` | string | yes | Email address for the student. |
| `firstName` | string | yes | Student first name. |
| `lastName` | string | no | Student last name. |
| `phone` | string | no | Student phone number. |
| `courseId` | number | yes | Course to enroll the student in. |
| `password` | string | no | Optional password for the student. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "magicLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `magicLink` | string | Magic login link returned after successful student creation. |

## Native endpoint

Through the native Xperiencify API, this operation is `POST /api/public/student/create/` (base URL `https://api.xperiencify.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-student-to-course.md) for the provider-specific parameters and requirements.

