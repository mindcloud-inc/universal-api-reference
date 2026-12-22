# <img src="https://images.mindcloud.co/apps/icons/cradl-ai_1775674313220.png" alt="Cradl AI logo" width="28" height="28"> Cradl AI: Universal API

Build AI agents to automate internal document workflows with AI-powered document processing and human review.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cradlAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cradl.ai
- **Vendor API docs:** https://docs.cradl.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cradlAI/actions/list-agents/run" \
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
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Cradl AI. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Cradl AI. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Cradl AI. |
| [List Agents](actions/list-agents.md) | read | Retrieves all agents from Cradl AI. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Cradl AI. |

### Agent Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent Run](actions/create-agent-run.md) | create | Creates a new agent run in Cradl AI. |
| [Delete Agent Run](actions/delete-agent-run.md) | delete | Deletes an existing agent run from Cradl AI. |
| [Get Agent Run](actions/get-agent-run.md) | read | Retrieves an agent run from Cradl AI. |
| [List Agent Runs](actions/list-agent-runs.md) | read | Retrieves all agent runs from Cradl AI. |
| [Update Agent Run](actions/update-agent-run.md) | update | Updates an existing agent run in Cradl AI. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Cradl AI. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Cradl AI. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Cradl AI. |
| [List Documents](actions/list-documents.md) | read | Retrieves all documents from Cradl AI. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Cradl AI. |

### Function

| Action | Operation | Description |
| --- | --- | --- |
| [Create Function](actions/create-function.md) | create | Creates a new function in Cradl AI. |
| [Delete Function](actions/delete-function.md) | delete | Deletes an existing function from Cradl AI. |
| [Get Function](actions/get-function.md) | read | Retrieves a function from Cradl AI. |
| [List Functions](actions/list-functions.md) | read | Retrieves all functions from Cradl AI. |
| [Update Function](actions/update-function.md) | update | Updates an existing function in Cradl AI. |

### Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hook](actions/create-hook.md) | create | Creates a new hook in Cradl AI. |
| [Delete Hook](actions/delete-hook.md) | delete | Deletes an existing hook from Cradl AI. |
| [Get Hook](actions/get-hook.md) | read | Retrieves a hook from Cradl AI. |
| [List Hooks](actions/list-hooks.md) | read | Retrieves all hooks from Cradl AI. |
| [Update Hook](actions/update-hook.md) | update | Updates an existing hook in Cradl AI. |

