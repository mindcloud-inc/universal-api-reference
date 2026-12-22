# <img src="https://images.mindcloud.co/apps/icons/relevance-ai_1773783738406.png" alt="Relevance AI logo" width="28" height="28"> Relevance AI: Universal API

Build, deploy, and manage AI agents, tools, tasks, knowledge, and workforces in Relevance AI.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/relevanceAI/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://relevanceai.com
- **Vendor API docs:** https://sdk.relevanceai.com/get_started/10_1/quickstart

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tools](actions/list-tools.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tool to Agent](actions/add-tool-to-agent.md) | update |  |
| [Delete Agent](actions/delete-agent.md) | delete |  |
| [Get Agent](actions/get-agent.md) | read |  |
| [List Agents](actions/list-agents.md) | read |  |
| [Remove Tool from Agent](actions/remove-tool-from-agent.md) | update |  |
| [Upsert Agent](actions/upsert-agent.md) | update |  |

### Knowledge Row

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Knowledge Set Rows](actions/get-knowledge-rows.md) | read |  |

### Knowledge Set

| Action | Operation | Description |
| --- | --- | --- |
| [List Knowledge Sets](actions/list-knowledge-sets.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Trigger Message](actions/get-agent-trigger-message.md) | read |  |
| [Get Workforce Task Messages](actions/get-workforce-task-messages.md) | read |  |
| [View Task Steps](actions/view-agent-task-steps.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Task](actions/approve-task.md) | update |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task Metadata](actions/get-task-metadata.md) | read |  |
| [Get Task Output Preview](actions/get-task-output-preview.md) | read |  |
| [Get Workforce Task Metadata](actions/get-workforce-task-metadata.md) | read |  |
| [List Agent Tasks](actions/list-agent-tasks.md) | read |  |
| [List Workforce Tasks](actions/list-workforce-tasks.md) | read |  |
| [Rerun Task](actions/rerun-task.md) | update |  |
| [Schedule Action In Task](actions/schedule-agent-action.md) | create |  |
| [Trigger Agent Task](actions/trigger-agent-task.md) | create |  |
| [Trigger Workforce Task](actions/trigger-workforce-task.md) | create |  |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Tool](actions/clone-tool.md) | create |  |
| [Create Tool](actions/create-tool.md) | create |  |
| [Delete Tool](actions/delete-tool.md) | delete |  |
| [Get Tool](actions/get-tool.md) | read |  |
| [List Agent Tools](actions/list-agent-tools.md) | read |  |
| [List Tools](actions/list-tools.md) | read |  |
| [Trigger Tool](actions/trigger-tool.md) | create |  |

### Workforce

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workforce](actions/get-workforce.md) | read |  |

