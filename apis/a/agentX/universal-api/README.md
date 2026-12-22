# <img src="https://images.mindcloud.co/apps/icons/icon_1774536661150.png" alt="AgentX logo" width="28" height="28"> AgentX: Universal API

AgentX: Create, manage, and deploy AI agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agentX/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.agentx.so/
- **Vendor API docs:** https://docs.agentx.so/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentX/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Detail](actions/get-agent-detail.md) | read | Retrieves an agent's details from AgentX. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from AgentX. |
| [List Agents As Object](actions/list-agents-as-object.md) | read | Retrieves agents as an object from AgentX. |

### Conversation Context

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Context](actions/add-conversation-context.md) | update | Updates conversation context in AgentX without triggering chat. |
| [Reset Conversation Context](actions/reset-conversation-context.md) | delete | Resets conversation context in AgentX. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in AgentX. |
| [Get Conversation Detail](actions/get-conversation-detail.md) | read | Retrieves conversation details from AgentX. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations for an agent from AgentX. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create | Sends a message to a conversation in AgentX. |
| [Send Message With Attachment](actions/send-message-with-attachment.md) | create | Sends a message with an attachment in AgentX. |

### Message Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message SSE](actions/send-message-sse.md) | create | Sends a conversation message over SSE in AgentX. |
| [Send Message SSE With Stream](actions/send-message-sse-with-stream.md) | create | Sends a conversation message with SSE streaming in AgentX. |

### Message Vote

| Action | Operation | Description |
| --- | --- | --- |
| [Vote On Message](actions/vote-on-message.md) | update | Updates a message vote in AgentX. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves the current user profile from AgentX. |

