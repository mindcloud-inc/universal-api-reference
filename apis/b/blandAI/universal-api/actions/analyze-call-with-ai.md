# Bland AI: Analyze Call With AI

Retrieves AI analysis for a call in Bland AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/analyze-call-with-ai/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bland AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/analyze-call-with-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "callId": "string",
    "goal": "string",
    "questions": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/analyze-call-with-ai/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "callId": "string",
      "goal": "string",
      "questions": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callId` | string | yes |  |
| `goal` | string | yes |  |
| `questions` | object<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        "string"
      ],
      "credits_used": 1,
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers` | array |  |
| `credits_used` | number |  |
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Bland AI API, this operation is `POST /v1/calls/{call_id}/analyze` (base URL `https://api.bland.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-call-with-ai.md) for the provider-specific parameters and requirements.

