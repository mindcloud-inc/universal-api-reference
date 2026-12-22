# Ringg AI: Edit Assistant

Updates an existing assistant in Ringg AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/edit-assistant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ringg AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/edit-assistant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operation": "string",
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/edit-assistant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "operation": "string",
      "agentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `operation` | string | yes |  |
| `agentId` | string | yes |  |
| `agentDisplayName` | string | no |  |
| `language` | string | no |  |
| `voiceId` | string | no |  |
| `secondaryVoiceId` | string | no |  |
| `secondaryLanguage` | string | no |  |
| `agentPrompt` | string | no |  |
| `customVariables[]` | array<string> | no |  |
| `numberId` | string | no |  |
| `kbId` | string | no |  |
| `whitelistedDomains[]` | array<string> | no |  |
| `voiceSpeed` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentId": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentId` | string |  |
| `message` | string |  |

## Native endpoint

Through the native Ringg AI API, this operation is `PATCH /agent/v1` (base URL `https://prod-api.ringg.ai/ca/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-assistant.md) for the provider-specific parameters and requirements.

