# SafetyCulture: Get Inspection Answers

Retrieves inspection answers from SafetyCulture.

```
POST https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/get-inspection-answers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SafetyCulture `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/get-inspection-answers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/get-inspection-answers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique identifier for the inspection |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datetimeAnswer": {
        "answer": "2026-05-07T12:00:00.000Z"
      },
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "questionId": "string",
      "siteAnswer": {
        "name": "Ava Chen"
      },
      "temperatureAnswer": {
        "answer": 1
      },
      "textAnswer": {
        "answer": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datetimeAnswer.answer` | date |  |
| `modifiedAt` | date |  |
| `questionId` | string |  |
| `siteAnswer.name` | string |  |
| `temperatureAnswer.answer` | number |  |
| `textAnswer.answer` | string |  |

## Native endpoint

Through the native SafetyCulture API, this operation is `GET /inspections/v1/answers/{id}` (base URL `https://api.safetyculture.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inspection-answers.md) for the provider-specific parameters and requirements.

