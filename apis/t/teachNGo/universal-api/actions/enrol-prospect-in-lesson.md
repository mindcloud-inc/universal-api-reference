# Teach 'n Go: Enrol Prospect in Lesson

Enrols a prospect in a Teach 'n Go lesson.

```
POST https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/enrol-prospect-in-lesson/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teach 'n Go `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/enrol-prospect-in-lesson/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lessonId": "string",
    "prospectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachNGo/actions/enrol-prospect-in-lesson/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lessonId": "string",
      "prospectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lessonId` | string | yes | The Teach 'n Go lesson ID to enrol the prospect into. |
| `prospectId` | string | yes | The prospect ID to enrol. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider enrollment confirmation message. |
| `status` | boolean | Whether the enrollment succeeded. |

## Native endpoint

Through the native Teach 'n Go API, this operation is `POST /globalApis/enrollProspect` (base URL `https://app.teachngo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrol-prospect-in-lesson.md) for the provider-specific parameters and requirements.

