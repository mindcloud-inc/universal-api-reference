# <img src="https://images.mindcloud.co/apps/icons/favicon_1775072928400.png" alt="Bolna logo" width="28" height="28"> Bolna: Universal API

Bolna is a Voice AI platform for creating, configuring, and managing voice AI agents and related telephony resources through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bolna/latest
- **Category:** Support / Contact Center
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bolna.ai/
- **Vendor API docs:** https://www.bolna.ai/docs/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Details](actions/get-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bolna/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new voice AI agent in Bolna. |
| [Get Agent](actions/get-agent.md) | read | Retrieves a specific Bolna voice AI agent. |
| [List Agents](actions/list-agents.md) | read | Retrieves all voice AI agents in your Bolna account. |
| [Patch Update Agent](actions/patch-update-agent.md) | update | Updates selected fields on an existing Bolna voice AI agent. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing voice AI agent in Bolna. |

### Agent Delete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing voice AI agent from Bolna. |

### Agent Stop Result

| Action | Operation | Description |
| --- | --- | --- |
| [Stop Agent Calls](actions/stop-agent-calls.md) | update | Stops queued calls for a specific Bolna agent. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Batches](actions/list-agent-batches.md) | read | Retrieves all batches for a specific Bolna agent. |

### Execution

| Action | Operation | Description |
| --- | --- | --- |
| [List All Agent Executions](actions/list-all-agent-executions.md) | read | Retrieves execution records for a specific Bolna agent. |

### Knowledgebase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledgebase from URL](actions/create-knowledgebase-from-url.md) | create | Creates a new knowledgebase in Bolna from a URL. |
| [Get Knowledgebase](actions/get-knowledgebase.md) | read | Retrieves a specific knowledgebase from your Bolna account. |
| [List All Knowledgebases](actions/list-all-knowledgebases.md) | read | Retrieves all knowledgebases in your Bolna account. |

### Knowledgebase Delete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Knowledgebase](actions/delete-knowledgebase.md) | delete | Deletes an existing knowledgebase from your Bolna account. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers configured in your Bolna account. |
| [Search Phone Numbers](actions/search-phone-numbers.md) | read | Finds available phone numbers by region, locality, or pattern. |

### Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Providers](actions/list-providers.md) | read | Retrieves providers configured in your Bolna account. |

### Sip Trunk

| Action | Operation | Description |
| --- | --- | --- |
| [List SIP Trunks](actions/list-sip-trunks.md) | read | Retrieves SIP trunks configured in your Bolna account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves your Bolna account details and usage limits. |

### Violation

| Action | Operation | Description |
| --- | --- | --- |
| [List Violations](actions/list-violations.md) | read | Retrieves violations for your Bolna account. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List All Voices](actions/list-all-voices.md) | read | Retrieves all voices available in your Bolna account. |

