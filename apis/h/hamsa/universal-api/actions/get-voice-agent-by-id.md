# Hamsa: Get Voice Agent By Id

Retrieves a voice agent from Hamsa.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-voice-agent-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-voice-agent-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "voiceAgentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-voice-agent-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "voiceAgentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voiceAgentId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "greetingMessage": "string",
      "id": "string",
      "lang": "string",
      "preamble": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentName` | string |  |
| `createdAt` | date |  |
| `description` | string |  |
| `greetingMessage` | string |  |
| `id` | string |  |
| `lang` | string |  |
| `preamble` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v1/voice-agents/:voiceAgentId` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-voice-agent-by-id.md) for the provider-specific parameters and requirements.

