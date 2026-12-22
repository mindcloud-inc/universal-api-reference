# Hireflix: List Interview Steps

Retrieves steps for an interview in Hireflix.

```
POST https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-interview-steps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hireflix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-interview-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-interview-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.id` | string | yes | The Hireflix interview ID. |
| `variables.stepId` | string | no | Optionally limit the response to one interview step ID. |
| `variables.stepIndex` | number | no | Optionally limit the response to one interview step index. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__typename": "Ava Chen",
      "completed": true,
      "completedAt": 1,
      "description": "string",
      "id": "string",
      "index": 1,
      "question": {
        "createdAt": 1,
        "id": "string",
        "thumbnail": "string",
        "type": "string",
        "url": "https://example.com"
      },
      "retakes": 1,
      "timeToAnswer": 1,
      "timeToThink": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__typename` | string |  |
| `completed` | boolean |  |
| `completedAt` | number |  |
| `description` | string |  |
| `id` | string |  |
| `index` | number |  |
| `question.createdAt` | number |  |
| `question.id` | string |  |
| `question.thumbnail` | string |  |
| `question.type` | string |  |
| `question.url` | string |  |
| `retakes` | number |  |
| `timeToAnswer` | number |  |
| `timeToThink` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Hireflix API, this operation is `POST me` (base URL `https://api.hireflix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-interview-steps.md) for the provider-specific parameters and requirements.

