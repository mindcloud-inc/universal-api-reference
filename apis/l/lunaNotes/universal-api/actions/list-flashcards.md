# LunaNotes: List Flashcards

Retrieves flashcards from LunaNotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-flashcards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LunaNotes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-flashcards/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-flashcards/run', {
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
| `include` | string | no | Comma-separated list of related resources to include. |
| `quizId` | string | no | Filter by quiz ID. |
| `videoId` | string | no | Filter by video ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "options": {},
      "question": "string",
      "quizId": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": "string",
      "video": {},
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string | Flashcard answer |
| `createdAt` | date | Creation timestamp |
| `id` | string | Unique identifier for the flashcard |
| `options` | object | Quiz options JSON |
| `question` | string | Flashcard question |
| `quizId` | string | Associated quiz ID |
| `type` | string | Flashcard type |
| `updatedAt` | date | Last update timestamp |
| `userId` | string | Owner user ID |
| `video` | object | Associated video object |
| `videoId` | string | Associated video ID |

## Native endpoint

Through the native LunaNotes API, this operation is `GET /v1/flashcards` (base URL `https://api.lunanotes.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-flashcards.md) for the provider-specific parameters and requirements.

