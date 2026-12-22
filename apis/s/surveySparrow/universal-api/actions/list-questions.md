# SurveySparrow: List Questions

Retrieves survey questions from SurveySparrow.

```
POST https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/list-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveySparrow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/list-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/list-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1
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
| `surveyId` | number | yes | ID of the survey. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tagName` | string | no | Filter questions by tag name. |
| `languageLabel` | string | no | Filter questions by language label. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotations": [
        "string"
      ],
      "choices": [
        "string"
      ],
      "created_at": {},
      "id": 1,
      "is_required": true,
      "multiple_answers": true,
      "parent_question_id": "string",
      "position": "string",
      "properties": {},
      "rtxt": "string",
      "scale_points": [
        "string"
      ],
      "section": {},
      "tags": [
        "string"
      ],
      "type": "string",
      "updated_at": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotations` | array<string> |  |
| `choices` | array<string> |  |
| `created_at` | object |  |
| `id` | number |  |
| `is_required` | boolean |  |
| `multiple_answers` | boolean |  |
| `parent_question_id` | string |  |
| `position` | string |  |
| `properties` | object |  |
| `rtxt` | string |  |
| `scale_points` | array<string> |  |
| `section` | object |  |
| `tags` | array<string> |  |
| `type` | string |  |
| `updated_at` | object |  |

## Native endpoint

Through the native SurveySparrow API, this operation is `GET /questions` (base URL `https://api.surveysparrow.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-questions.md) for the provider-specific parameters and requirements.

