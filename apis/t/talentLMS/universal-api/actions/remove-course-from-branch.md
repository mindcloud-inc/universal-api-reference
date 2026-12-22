# TalentLMS: Remove Course from Branch

Removes a course from a branch in TalentLMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/remove-course-from-branch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentLMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/remove-course-from-branch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "branchId": "string",
    "courseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/remove-course-from-branch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "branchId": "string",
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
| `branchId` | list | yes | Numeric branch ID. |
| `courseId` | number | yes | Numeric course ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native TalentLMS API returns.

## Native endpoint

Through the native TalentLMS API, this operation is `DELETE /branch-courses` (base URL `https://{{credentials.domain}}.talentlms.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-course-from-branch.md) for the provider-specific parameters and requirements.

