# <img src="https://images.mindcloud.co/apps/icons/assign-x_1782739371713.png" alt="AssignX logo" width="28" height="28"> AssignX: Universal API

AssignX is an AI sales agent platform whose public API is still documented on the legacy AgentX domain. This app wraps the documented REST API for reading agents and managing agent conversations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/assignX/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.assignx.ai
- **Vendor API docs:** https://docs.agentx.so/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assignX/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agents](actions/list-agents.md) | read | Retrieves agents you can access in AssignX. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in AssignX. |
| [Get Conversation Detail](actions/get-conversation-detail.md) | read | Retrieves detailed conversation data from AssignX. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations for an AssignX agent. |
| [Reset Conversation Context](actions/reset-conversation-context.md) | delete | Resets stored conversation context in AssignX. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message to Conversation](actions/send-message-to-conversation.md) | create | Sends a message in an AssignX conversation. |
| [Send Message to Conversation (SSE)](actions/send-message-to-conversation-sse.md) | create | Sends a message and returns SSE events in AssignX. |
| [Send Message to Conversation (SSE) with Stream](actions/send-message-to-conversation-sse-with-stream.md) | create | Sends a message and returns streamed JSON SSE events. |
| [Send Message to Conversation with Attachment](actions/send-message-to-conversation-with-attachment.md) | create | Sends a message with an attachment in AssignX. |

### Trace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prompt Trace Detail](actions/get-prompt-trace-detail.md) | read | Retrieves prompt trace details from AssignX. |
| [Get Prompt Trace for Message](actions/get-prompt-trace-for-message.md) | read | Retrieves a prompt trace for an AssignX message. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves the current user profile from AssignX. |

