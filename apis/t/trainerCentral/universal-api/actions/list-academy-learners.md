# TrainerCentral: List Academy Learners

Retrieves academy learners from TrainerCentral.

```
POST https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-academy-learners/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrainerCentral `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-academy-learners/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/list-academy-learners/run', {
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
      "email": "ava@example.com",
      "id": "string",
      "links": {
        "enrolledCourses": "https://example.com",
        "enrolledSessions": "https://example.com"
      },
      "loginType": "string",
      "name": "Ava Chen",
      "noofLogin": "string",
      "orgId": "string",
      "orgMemberId": "string",
      "role": "string",
      "status": "string",
      "time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `id` | string |  |
| `links.enrolledCourses` | string |  |
| `links.enrolledSessions` | string |  |
| `loginType` | string |  |
| `name` | string |  |
| `noofLogin` | string |  |
| `orgId` | string |  |
| `orgMemberId` | string |  |
| `role` | string |  |
| `status` | string |  |
| `time` | string |  |

## Native endpoint

Through the native TrainerCentral API, this operation is `GET /portalMembers.json` (base URL `{{credentials.academyUrl}}/api/v4/{{credentials.orgId}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-academy-learners.md) for the provider-specific parameters and requirements.

