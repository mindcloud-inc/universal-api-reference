# Stackoverflow: List Related Questions

Retrieves related questions from Stackoverflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/list-related-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stackoverflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/list-related-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids": "string",
    "site": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/list-related-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids": "string",
      "site": "string"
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
| `ids` | string | yes | Semicolon-delimited question IDs to resolve related questions for. |
| `site` | string | yes | API site parameter, for example stackoverflow. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer_count": 1,
      "content_license": "string",
      "creation_date": "2026-05-07T12:00:00.000Z",
      "is_answered": true,
      "last_activity_date": "2026-05-07T12:00:00.000Z",
      "link": "https://example.com",
      "question_id": 1,
      "score": 1,
      "tags": [
        "string"
      ],
      "title": "string",
      "view_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer_count` | number |  |
| `content_license` | string |  |
| `creation_date` | date |  |
| `is_answered` | boolean |  |
| `last_activity_date` | date |  |
| `link` | string |  |
| `question_id` | number |  |
| `score` | number |  |
| `tags` | array<string> |  |
| `title` | string |  |
| `view_count` | number |  |

## Native endpoint

Through the native Stackoverflow API, this operation is `GET /questions/[:ids]/related` (base URL `https://api.stackexchange.com/2.3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-related-questions.md) for the provider-specific parameters and requirements.

