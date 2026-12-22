# Mihu AI: Get Full Transcript with Conversation Messages and Evaluations



```
POST https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-full-transcript-with-conversation-messages-and-evaluations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mihu AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-full-transcript-with-conversation-messages-and-evaluations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-full-transcript-with-conversation-messages-and-evaluations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "coachingAgentUuid": "string",
      "conversation": {
        "id": "string",
        "messages": [
          {
            "content": "string",
            "role": "string"
          }
        ],
        "plain": "string"
      },
      "evaluations": {},
      "id": "string",
      "processedAt": "2026-05-07T12:00:00.000Z",
      "qaAgentUuid": "string",
      "referenceId": "string",
      "session": {
        "id": "string",
        "status": "string",
        "type": "string"
      },
      "status": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `coachingAgentUuid` | string |  |
| `conversation.id` | string |  |
| `conversation.messages[].content` | string |  |
| `conversation.messages[].role` | string |  |
| `conversation.plain` | string |  |
| `evaluations` | object |  |
| `id` | string |  |
| `processedAt` | date |  |
| `qaAgentUuid` | string |  |
| `referenceId` | string |  |
| `session.id` | string |  |
| `session.status` | string |  |
| `session.type` | string |  |
| `status` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native Mihu AI API, this operation is `GET /api/v1/transcriptions/:uuid/transcript` (base URL `https://{{credentials.subdomain}}.mindhunters.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-full-transcript-with-conversation-messages-and-evaluations.md) for the provider-specific parameters and requirements.

