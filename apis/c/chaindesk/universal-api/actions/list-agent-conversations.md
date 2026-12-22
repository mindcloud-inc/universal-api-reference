# Chaindesk: List Agent Conversations

Retrieves conversations for an agent in Chaindesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-agent-conversations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chaindesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-agent-conversations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chaindesk/actions/list-agent-conversations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `agentId` | string | yes |  |
| `take` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent": {
        "createdAt": "string",
        "description": "string",
        "formId": "string",
        "handle": "string",
        "hidden": true,
        "iconUrl": "https://example.com",
        "id": "string",
        "includeSources": true,
        "interfaceConfig": {},
        "modelName": "Ava Chen",
        "name": "Ava Chen",
        "nbQueries": 1,
        "organizationId": "string",
        "ownerId": "string",
        "prompt": "string",
        "promptType": "string",
        "restrictKnowledge": true,
        "systemPrompt": "string",
        "temperature": 1,
        "updatedAt": "string",
        "useLanguageDetection": true,
        "useMarkdown": true,
        "userPrompt": "string",
        "visibility": "string"
      },
      "agentId": "string",
      "channel": "string",
      "channelCredentialsId": "string",
      "channelExternalId": "string",
      "createdAt": "string",
      "formId": "string",
      "id": "string",
      "isAiEnabled": true,
      "mailInboxId": "string",
      "messages": {
        "agentId": "string",
        "contactId": "string",
        "conversationId": "string",
        "createdAt": "string",
        "eval": "string",
        "externalId": "string",
        "from": "string",
        "html": "string",
        "id": "string",
        "inputId": "string",
        "metadata": "string",
        "read": true,
        "sources": "string",
        "text": "string",
        "updatedAt": "string",
        "usage": "string",
        "userId": "string",
        "visitorId": "string"
      },
      "metadata": {
        "country": "string"
      },
      "organizationId": "string",
      "priority": "string",
      "status": "string",
      "title": "string",
      "updatedAt": "string",
      "userId": "string",
      "visitorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent` | object |  |
| `agent.createdAt` | string |  |
| `agent.description` | string |  |
| `agent.formId` | string |  |
| `agent.handle` | string |  |
| `agent.hidden` | boolean |  |
| `agent.iconUrl` | string |  |
| `agent.id` | string |  |
| `agent.includeSources` | boolean |  |
| `agent.interfaceConfig` | object |  |
| `agent.modelName` | string |  |
| `agent.name` | string |  |
| `agent.nbQueries` | number |  |
| `agent.organizationId` | string |  |
| `agent.ownerId` | string |  |
| `agent.prompt` | string |  |
| `agent.promptType` | string |  |
| `agent.restrictKnowledge` | boolean |  |
| `agent.systemPrompt` | string |  |
| `agent.temperature` | number |  |
| `agent.updatedAt` | string |  |
| `agent.useLanguageDetection` | boolean |  |
| `agent.useMarkdown` | boolean |  |
| `agent.userPrompt` | string |  |
| `agent.visibility` | string |  |
| `agentId` | string |  |
| `channel` | string |  |
| `channelCredentialsId` | string |  |
| `channelExternalId` | string |  |
| `createdAt` | string |  |
| `formId` | string |  |
| `id` | string |  |
| `isAiEnabled` | boolean |  |
| `mailInboxId` | string |  |
| `messages` | array<object> |  |
| `messages.agentId` | string |  |
| `messages.contactId` | string |  |
| `messages.conversationId` | string |  |
| `messages.createdAt` | string |  |
| `messages.eval` | string |  |
| `messages.externalId` | string |  |
| `messages.from` | string |  |
| `messages.html` | string |  |
| `messages.id` | string |  |
| `messages.inputId` | string |  |
| `messages.metadata` | string |  |
| `messages.read` | boolean |  |
| `messages.sources` | string |  |
| `messages.text` | string |  |
| `messages.updatedAt` | string |  |
| `messages.usage` | string |  |
| `messages.userId` | string |  |
| `messages.visitorId` | string |  |
| `metadata` | object |  |
| `metadata.country` | string |  |
| `organizationId` | string |  |
| `priority` | string |  |
| `status` | string |  |
| `title` | string |  |
| `updatedAt` | string |  |
| `userId` | string |  |
| `visitorId` | string |  |

## Native endpoint

Through the native Chaindesk API, this operation is `GET /conversations` (base URL `https://app.chaindesk.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agent-conversations.md) for the provider-specific parameters and requirements.

