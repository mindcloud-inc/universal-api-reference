# <img src="https://images.mindcloud.co/apps/icons/mona-ai_1776823511030.png" alt="Mona AI logo" width="28" height="28"> Mona AI: Universal API

Mona AI is an HR and staffing automation platform for recruiting workflows, matching, CV parsing, agents, webhooks, and pipeline automation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/monaAI/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mona-ai.de/en
- **Vendor API docs:** https://api-docs.mona-ai.cloud/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Key Validity](actions/check-api-key-validity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/check-api-key-validity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Info](actions/get-agent-info.md) | read | Retrieves a specific agent from Mona AI. |
| [Get Agents](actions/get-agents.md) | read | Retrieves agents from Mona AI. |

### Agent Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Response](actions/get-agent-response.md) | read | Gets a response from a Mona AI agent. |

### Agent Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Result](actions/get-agent-result.md) | read | Retrieves an agent result from Mona AI. |

### Agent Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tools From Agent](actions/get-tools-from-agent.md) | read | Retrieves tools for an agent from Mona AI. |

### Agent Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Workflow](actions/get-agent-workflow.md) | read | Retrieves a workflow for a Mona AI agent. |

### Api Key Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key Permission](actions/check-api-key-permission.md) | read | Checks whether a Mona AI API key has a specific permission. |

### Api Key Validity

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key Validity](actions/check-api-key-validity.md) | read | Checks whether a Mona AI API key is valid. |

### Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Applicants](actions/get-applicants.md) | read | Retrieves applicants from Mona AI. |

### Applicant Job Match

| Action | Operation | Description |
| --- | --- | --- |
| [Match Applicant With Job Offer](actions/match-applicant-with-job-offer.md) | read | Matches an applicant with a job offer in Mona AI. |

### Applicant Profile Sent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profiles Sent By Applicant](actions/get-profiles-sent-by-applicant.md) | read | Retrieves sent profiles for an applicant from Mona AI. |

### Company Knowledge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Knowledge](actions/get-company-knowledge.md) | read | Retrieves company knowledge from Mona AI. |

### Company Knowledge Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Company Knowledge](actions/search-company-knowledge.md) | read | Finds company knowledge in Mona AI. |

### Document Text

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Text](actions/extract-document-text.md) | read | Extracts text from a document in Mona AI. |

### Finished Applicant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Finished Applicants](actions/get-finished-applicants.md) | read | Retrieves finished applicants from Mona AI. |

### Folder Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder Contents](actions/get-folder-contents.md) | read | Retrieves folder contents from Mona AI. |

### Interview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interviews](actions/get-interviews.md) | read | Retrieves interviews from Mona AI. |

### Job Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Offers](actions/get-job-offers.md) | read | Retrieves job offers from Mona AI. |

### Job Offer Applicant Match

| Action | Operation | Description |
| --- | --- | --- |
| [Match Job Offer With Applicants](actions/match-job-offer-with-applicants.md) | read | Matches a job offer with applicants in Mona AI. |

### Knowledge Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Categories](actions/get-knowledge-categories.md) | read | Retrieves knowledge categories from Mona AI. |

### Knowledge Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Structure](actions/get-knowledge-structure.md) | read | Retrieves the knowledge structure from Mona AI. |

### Matching Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Matching Results](actions/get-matching-results.md) | read | Retrieves applicant matching results from Mona AI. |

### Mcp Health

| Action | Operation | Description |
| --- | --- | --- |
| [MCP Health Check](actions/mcp-health-check.md) | read | Retrieves MCP server health from Mona AI. |

### Mcp Tool

| Action | Operation | Description |
| --- | --- | --- |
| [List MCP Tools](actions/list-mcp-tools.md) | read | Retrieves MCP tools from Mona AI. |

### Monari Agent Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monari Agent Response](actions/get-monari-agent-response.md) | read | Gets a response from a Mona AI Monari agent. |

### Parsed Applicant Cv

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Applicant CV](actions/parse-applicant-cv.md) | read | Parses an applicant CV in Mona AI. |

### Parsed Cv

| Action | Operation | Description |
| --- | --- | --- |
| [Parse CV Document](actions/parse-cv-document.md) | read | Parses a CV document in Mona AI. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline from Mona AI. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Mona AI. |

### Pipeline Execution

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Executions](actions/list-pipeline-executions.md) | read | Retrieves pipeline executions from Mona AI. |

### Profile Sent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profiles Sent](actions/get-profiles-sent.md) | read | Retrieves sent profiles from Mona AI. |

### Scheduled Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scheduled Workflows](actions/get-scheduled-workflows.md) | read | Retrieves scheduled workflows from Mona AI. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Tools](actions/get-all-tools.md) | read | Retrieves all tools from Mona AI. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves a user profile from Mona AI. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Workflows](actions/get-active-workflows.md) | read | Retrieves active workflows from Mona AI. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from Mona AI. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Mona AI. |

### Workflow Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Execution](actions/get-workflow-execution.md) | read | Retrieves a workflow execution from Mona AI. |
| [List Workflow Executions](actions/list-workflow-executions.md) | read | Retrieves workflow executions from Mona AI. |

