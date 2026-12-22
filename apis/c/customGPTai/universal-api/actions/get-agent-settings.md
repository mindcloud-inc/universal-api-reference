# CustomGPT.ai: Get Agent Settings

Retrieves current agent settings from CustomGPT.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-agent-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CustomGPT.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-agent-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/get-agent-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | The project ID of the agent to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agentCapability": "string",
      "canExportConversation": true,
      "canShareConversation": true,
      "chatbotModel": "string",
      "chatbotMsgLang": "string",
      "defaultPrompt": "string",
      "enableCitations": 1,
      "exampleQuestions": [
        "string"
      ],
      "markdownEnabled": true,
      "personaInstructions": "string",
      "removeBranding": true,
      "responseSource": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentCapability` | string |  |
| `canExportConversation` | boolean |  |
| `canShareConversation` | boolean |  |
| `chatbotModel` | string |  |
| `chatbotMsgLang` | string |  |
| `defaultPrompt` | string |  |
| `enableCitations` | number |  |
| `exampleQuestions` | array<string> |  |
| `markdownEnabled` | boolean |  |
| `personaInstructions` | string |  |
| `removeBranding` | boolean |  |
| `responseSource` | string |  |

## Native endpoint

Through the native CustomGPT.ai API, this operation is `GET /projects/:projectId/settings` (base URL `https://app.customgpt.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-settings.md) for the provider-specific parameters and requirements.

