# Mentortools: Get Course Module Info

Retrieves detailed course module information from Mentortools.

```
POST https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/get-course-module-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mentortools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/get-course-module-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mentortools/actions/get-course-module-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moduleId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moduleId` | number | yes | The module ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "done": true,
      "result": {
        "courseId": 1,
        "id": 1,
        "order": 1,
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `done` | boolean |  |
| `result.courseId` | number |  |
| `result.id` | number |  |
| `result.order` | number |  |
| `result.title` | string |  |

## Native endpoint

Through the native Mentortools API, this operation is `GET /courses/v1/modules/:module_id/info` (base URL `https://app.mentortools.com/public_api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-course-module-info.md) for the provider-specific parameters and requirements.

