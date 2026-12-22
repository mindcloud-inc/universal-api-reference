# TrainerCentral: List Course Members

Retrieves course members from TrainerCentral.

```
POST https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-course-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrainerCentral `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-course-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-course-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `courseId` | string | yes | The TrainerCentral course ID whose learner membership list should be fetched. |
| `searchText` | string | no | Optional learner name search text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedLesson": 1,
      "completionPercentage": 1,
      "country": "string",
      "course": "string",
      "courseId": "string",
      "courseMembersId": "string",
      "email": "ava@example.com",
      "enrolledTime": 1,
      "formattedTotalRevenue": "string",
      "id": "string",
      "imageUrl": "https://example.com",
      "ipAddress": "string",
      "lastLogin": 1,
      "name": "Ava Chen",
      "orgId": "string",
      "orgMemberId": "string",
      "role": "string",
      "status": "string",
      "time": 1,
      "totalLesson": 1,
      "totalRevenue": 1,
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedLesson` | number | Number of completed lessons in the course. |
| `completionPercentage` | number | Course completion percentage. |
| `country` | string | Learner country. |
| `course` | string | Course ID. |
| `courseId` | string | Course ID. |
| `courseMembersId` | string | TrainerCentral course-member record ID. |
| `email` | string | Learner email address. |
| `enrolledTime` | number | Course enrollment time in milliseconds since epoch. |
| `formattedTotalRevenue` | string | Formatted revenue string for this learner in the course. |
| `id` | string | Course-member record ID. |
| `imageUrl` | string | Learner profile image URL. |
| `ipAddress` | string | Last known learner IP address. |
| `lastLogin` | number | Learner last login time in milliseconds since epoch. |
| `name` | string | Learner display name. |
| `orgId` | string | TrainerCentral academy org ID. |
| `orgMemberId` | string | TrainerCentral academy member ID. |
| `role` | string | TrainerCentral role code for the course member. |
| `status` | string | TrainerCentral learner-course status code. |
| `time` | number | Last update time in milliseconds since epoch. |
| `totalLesson` | number | Total number of lessons in the course. |
| `totalRevenue` | number | Total revenue for this learner in the course. |
| `userId` | string | TrainerCentral user ID. |

## Native endpoint

Through the native TrainerCentral API, this operation is `GET /course/:courseId/courseMembers.json` (base URL `{{credentials.academyUrl}}/api/v4/{{credentials.orgId}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-course-members.md) for the provider-specific parameters and requirements.

