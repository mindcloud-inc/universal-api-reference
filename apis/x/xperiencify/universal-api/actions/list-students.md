# Xperiencify: List Students

Retrieves students from Xperiencify with an optional course filter.

```
POST https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/list-students/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xperiencify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/list-students/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/list-students/run', {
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
| `courseId` | number | no | Filter students by course. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "students": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `students[]` | array<object> | Student rows returned by the list endpoint. This trial account currently returns an empty array, so nested student fields could not be confirmed from runtime. |

## Native endpoint

Through the native Xperiencify API, this operation is `GET /api/public/coach/students/` (base URL `https://api.xperiencify.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-students.md) for the provider-specific parameters and requirements.

