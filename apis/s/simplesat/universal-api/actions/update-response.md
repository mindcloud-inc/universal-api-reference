# Simplesat: Update Response

Updates an existing response in Simplesat.

```
POST https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/update-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplesat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/update-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "responseId": "string",
    "surveyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplesat/actions/update-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "responseId": "string",
      "surveyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes |  |
| `tags[]` | array<string> | no |  |
| `answers[]` | array<object> | no |  |
| `teamMembers[]` | array<object> | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `responseId` | string | yes | The ID of the response to update |
| `ticket` | object | no |  |
| `customer` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "choice": "string",
      "choice_label": "string",
      "choices": [
        "string"
      ],
      "comment": "string",
      "follow_up_answer": "string",
      "follow_up_answer_choice": "string",
      "follow_up_answer_choices": [
        "string"
      ],
      "follow_up_question": {},
      "id": 1,
      "question": {},
      "sentiment": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `choice` | string |  |
| `choice_label` | string |  |
| `choices` | array<string> |  |
| `comment` | string |  |
| `follow_up_answer` | string |  |
| `follow_up_answer_choice` | string |  |
| `follow_up_answer_choices` | array<string> |  |
| `follow_up_question` | object |  |
| `id` | number |  |
| `question` | object |  |
| `sentiment` | string |  |

## Native endpoint

Through the native Simplesat API, this operation is `PUT /api/v1/responses/:response_id/update` (base URL `https://api.simplesat.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-response.md) for the provider-specific parameters and requirements.

