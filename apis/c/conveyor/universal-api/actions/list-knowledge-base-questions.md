# Conveyor: List Knowledge Base Questions

Retrieves knowledge base questions from Conveyor.

```
POST https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-knowledge-base-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conveyor `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-knowledge-base-questions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conveyor/actions/list-knowledge-base-questions/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | no | Knowledge base question verification status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "page": 1,
      "per_page": 1,
      "questions": [
        {
          "answer": "string",
          "id": "string",
          "question": "string",
          "status": "string"
        }
      ],
      "total_pages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | number |  |
| `per_page` | number |  |
| `questions` | array<object> |  |
| `questions[].answer` | string |  |
| `questions[].id` | string |  |
| `questions[].question` | string |  |
| `questions[].status` | string |  |
| `total_pages` | number |  |

## Native endpoint

Through the native Conveyor API, this operation is `GET /v2/knowledge_base/questions` (base URL `https://api.conveyor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-knowledge-base-questions.md) for the provider-specific parameters and requirements.

