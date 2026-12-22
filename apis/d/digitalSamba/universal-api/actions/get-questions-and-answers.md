# Digital Samba: Get questions and answers

Retrieves room questions and answers from Digital Samba.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-questions-and-answers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Samba `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-questions-and-answers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "room": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-questions-and-answers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "room": "string"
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
| `room` | string | yes | Room path parameter. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | no | UUID of the session. |
| `after` | string | no | The UUID of the question after which records will be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        {}
      ],
      "createdAt": "string",
      "externalParticipantId": "string",
      "id": "string",
      "participantId": "string",
      "participantName": "Ava Chen",
      "question": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers` | array<object> |  |
| `createdAt` | string |  |
| `externalParticipantId` | string |  |
| `id` | string |  |
| `participantId` | string |  |
| `participantName` | string |  |
| `question` | string |  |

## Native endpoint

Through the native Digital Samba API, this operation is `GET /rooms/:room/questions` (base URL `https://api.digitalsamba.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-questions-and-answers.md) for the provider-specific parameters and requirements.

