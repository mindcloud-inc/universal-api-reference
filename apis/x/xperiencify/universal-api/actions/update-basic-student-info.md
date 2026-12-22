# Xperiencify: Update Basic Student Info

Updates a student's basic information in Xperiencify.

```
POST https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/update-basic-student-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xperiencify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/update-basic-student-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "studentEmail": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/update-basic-student-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "studentEmail": "ava@example.com"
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
| `firstName` | string | no | Updated first name. |
| `lastName` | string | no | Updated last name. |
| `phone` | string | no | Updated phone number. |
| `password` | string | no | Updated password. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Xperiencify API returns.

## Native endpoint

Through the native Xperiencify API, this operation is `PATCH /api/public/student/update/` (base URL `https://api.xperiencify.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-basic-student-info.md) for the provider-specific parameters and requirements.

