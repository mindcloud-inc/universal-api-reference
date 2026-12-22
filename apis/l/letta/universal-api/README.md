# <img src="https://images.mindcloud.co/apps/icons/letta-icon_1778269322511.png" alt="Letta logo" width="28" height="28"> Letta: Universal API

Build, manage, and message stateful Letta agents with persistent memory.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/letta/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.letta.com
- **Vendor API docs:** https://docs.letta.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/letta/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (25)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Letta. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Letta. |
| [List Agents](actions/list-agents.md) | read | Retrieves a list of agents from Letta. |
| [Retrieve Agent](actions/retrieve-agent.md) | read | Retrieves an existing agent from Letta. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Letta. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversations](actions/list-conversations.md) | read | Retrieves a list of conversations from Letta. |

### Memory Block

| Action | Operation | Description |
| --- | --- | --- |
| [Create Block](actions/create-block.md) | create | Creates a new block in Letta. |
| [List Agent Memory Blocks](actions/list-agent-memory-blocks.md) | read | Retrieves core memory blocks for an agent in Letta. |
| [List Blocks](actions/list-blocks.md) | read | Retrieves a list of blocks from Letta. |
| [Retrieve Agent Memory Block](actions/retrieve-agent-memory-block.md) | read | Retrieves a core memory block from Letta by label. |
| [Update Agent Memory Block](actions/update-agent-memory-block.md) | update | Updates a core memory block in Letta by label. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Agent Message](actions/cancel-agent-message.md) | update |  |
| [Create Agent Message](actions/create-agent-message.md) | create | Processes a user message through an agent in Letta. |
| [Create Agent Message Async](actions/create-agent-message-async.md) | create | Starts an asynchronous agent message run in Letta. |
| [List Agent Messages](actions/list-agent-messages.md) | read | Retrieves messages from an agent in Letta. |
| [Reset Agent Messages](actions/reset-agent-messages.md) | update | Resets an agent's messages in Letta. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves available LLM models from Letta. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [List Runs](actions/list-runs.md) | read | Retrieves a list of runs from Letta. |
| [Retrieve Run](actions/retrieve-run.md) | read | Retrieves an existing run from Letta. |

### Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Agent Messages](actions/summarize-agent-messages.md) | create | Summarizes an agent's conversation history in Letta. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Tool To Agent](actions/attach-tool-to-agent.md) | update | Attaches a tool to an agent in Letta. |
| [Create Tool](actions/create-tool.md) | create | Creates a new tool in Letta. |
| [Detach Tool From Agent](actions/detach-tool-from-agent.md) | update | Detaches a tool from an agent in Letta. |
| [List Agent Tools](actions/list-agent-tools.md) | read | Retrieves tools attached to an agent in Letta. |
| [List Tools](actions/list-tools.md) | read | Retrieves a list of tools from Letta. |

