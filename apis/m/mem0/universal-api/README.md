# <img src="https://images.mindcloud.co/apps/icons/mem0-logo_1776095534053.jpeg" alt="Mem0 logo" width="28" height="28"> Mem0: Universal API

Memory layer for AI agents and applications, with APIs for storing, searching, updating, exporting, and managing user-scoped memories, organizations, projects, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mem0/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mem0.ai
- **Vendor API docs:** https://docs.mem0.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mem0/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Entity](actions/delete-entity.md) | delete | Deletes an entity from Mem0. |
| [List Entities](actions/list-entities.md) | read | Retrieves entities from Mem0. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Mem0. |
| [List Events](actions/list-events.md) | read | Retrieves events from Mem0. |

### Memory

| Action | Operation | Description |
| --- | --- | --- |
| [Add Memories](actions/add-memories.md) | create |  |
| [Batch Delete Memories](actions/batch-delete-memories.md) | delete | Deletes multiple memories from Mem0. |
| [Batch Update Memories](actions/batch-update-memories.md) | update | Updates multiple memories in Mem0. |
| [Delete Memories](actions/delete-memories.md) | delete | Deletes memories from Mem0 by scope or filter. |
| [Delete Memory](actions/delete-memory.md) | delete | Deletes an existing memory from Mem0. |
| [Get Memory](actions/get-memory.md) | read | Retrieves a memory from Mem0. |
| [List Memories](actions/list-memories.md) | read |  |
| [Search Memories](actions/search-memories.md) | read |  |
| [Update Memory](actions/update-memory.md) | update | Updates an existing memory in Mem0. |

### Memory Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Memory Export](actions/create-memory-export.md) | create | Creates a new memory export job in Mem0. |
| [Get Memory Export](actions/get-memory-export.md) | read | Retrieves a memory export from Mem0. |

### Memory Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Memory Feedback](actions/submit-memory-feedback.md) | create | Submits feedback for a memory in Mem0. |

### Memory History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Memory History](actions/get-memory-history.md) | read | Retrieves a memory history from Mem0. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Mem0. |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an organization from Mem0. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Mem0. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Mem0. |

### Organization Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Organization Member](actions/add-organization-member.md) | create | Adds a member to an organization in Mem0. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves organization members from Mem0. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Mem0. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from Mem0. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Mem0. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Mem0. |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Member](actions/add-project-member.md) | create | Adds a member to a project in Mem0. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Mem0. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Mem0. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Mem0. |
| [List Project Webhooks](actions/list-project-webhooks.md) | read | Retrieves project webhooks from Mem0. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Mem0. |

