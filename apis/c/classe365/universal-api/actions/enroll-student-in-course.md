# Classe365: Enroll Student in Course

Enrolls a student in a course in Classe365.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/enroll-student-in-course/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/enroll-student-in-course/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/enroll-student-in-course/run', {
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
| `acds_id` | string | no | Academic session id. |
| `class_id` | string | no | Class id. |
| `section_id` | string | no | Section id. |
| `status` | string | no | Enrollment status code, such as I for In Progress. |
| `student_id` | string | no | Student id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acdsId": 1,
      "classId": 1,
      "sectionId": 1,
      "status": "string",
      "studentId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acdsId` | number |  |
| `classId` | number |  |
| `sectionId` | number |  |
| `status` | string |  |
| `studentId` | number |  |

## Native endpoint

Through the native Classe365 API, this operation is `POST /rest/studentCourseEnroll` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enroll-student-in-course.md) for the provider-specific parameters and requirements.

