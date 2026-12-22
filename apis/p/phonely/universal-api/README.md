# <img src="https://images.mindcloud.co/apps/icons/phonely-icon-filled-256_1774620935009.png" alt="Phonely logo" width="28" height="28"> Phonely: Universal API

Manage AI voice agents, calls, phone numbers, and knowledge bases

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/phonely/latest
- **Category:** Support / Contact Center
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.phonely.ai
- **Vendor API docs:** https://docs.phonely.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Agent](actions/get-agent.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phonely/actions/get-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string",
    "agentId": "string"
  }
}'
```

## Actions (19)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Agent](actions/duplicate-agent.md) | create | Creates a duplicate agent in Phonely. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Phonely. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from Phonely. |
| [Update Agent](actions/update-agent.md) | update | Updates an agent in Phonely. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Phonely. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls for a Phonely agent. |
| [Set Post-Call Outcome](actions/set-post-call-outcome.md) | update | Updates a post-call outcome in Phonely. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Add Agent Documents](actions/add-agent-documents.md) | create | Adds documents to a Phonely agent. |
| [Delete Agent Documents](actions/delete-agent-documents.md) | delete | Deletes agent documents from Phonely. |
| [List Agent Documents](actions/list-agent-documents.md) | read | Retrieves agent documents from Phonely. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Phonely. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Add Agent Websites](actions/add-agent-websites.md) | create | Adds websites to a Phonely agent. |
| [Delete Agent Websites](actions/delete-agent-websites.md) | delete | Deletes agent websites from Phonely. |
| [List Agent Websites](actions/list-agent-websites.md) | read | Retrieves agent websites from Phonely. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Block List Numbers](actions/add-block-list-numbers.md) | create | Adds phone numbers to the Phonely block list. |
| [Delete Block List Numbers](actions/delete-block-list-numbers.md) | delete | Deletes phone numbers from the Phonely block list. |
| [List Block List](actions/list-block-list.md) | read | Retrieves blocked phone numbers from Phonely. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves usage from Phonely. |

### Voices

| Action | Operation | Description |
| --- | --- | --- |
| [List Voices](actions/list-voices.md) | read | Retrieves voices from Phonely. |

