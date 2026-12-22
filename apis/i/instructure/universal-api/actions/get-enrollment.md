# Instructure: Get Enrollment

Retrieves an enrollment from Instructure Canvas.

```
POST https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-enrollment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instructure `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-enrollment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": "1",
    "enrollmentId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-enrollment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": "1",
      "enrollmentId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseId` | string | yes | The Canvas course ID. Default: `1`. |
| `enrollmentId` | string | yes | The Canvas enrollment ID. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "courseId": 1,
      "createdAt": "string",
      "enrollmentState": "string",
      "id": 1,
      "lastActivityAt": "string",
      "role": "string",
      "type": "string",
      "updatedAt": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `courseId` | number |  |
| `createdAt` | string |  |
| `enrollmentState` | string |  |
| `id` | number |  |
| `lastActivityAt` | string |  |
| `role` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Instructure API, this operation is `GET /courses/:course_id/enrollments/:enrollment_id` (base URL `https://canvas.instructure.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-enrollment.md) for the provider-specific parameters and requirements.

