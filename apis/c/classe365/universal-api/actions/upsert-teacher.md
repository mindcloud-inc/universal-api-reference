# Classe365: Upsert Teacher

Creates or updates a teacher in Classe365.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/upsert-teacher/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/upsert-teacher/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/upsert-teacher/run', {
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
| `first_name` | string | no | Teacher first name. |
| `gender` | string | no | Teacher gender. |
| `id` | string | no | Teacher id for updates. |
| `is_academic` | string | no | 1 for academic teacher. |
| `last_name` | string | no | Teacher last name. |
| `teacher_contact` | string | no | Teacher contact number. |
| `teacher_dob` | string | no | Teacher date of birth in YYYY-MM-DD. |
| `teacher_email` | string | no | Teacher email. |
| `teacher_id` | string | no | Teacher code/identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "teacherEmail": "ava@example.com",
      "teacherId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `teacherEmail` | string |  |
| `teacherId` | string |  |

## Native endpoint

Through the native Classe365 API, this operation is `POST /rest/teacher` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-teacher.md) for the provider-specific parameters and requirements.

