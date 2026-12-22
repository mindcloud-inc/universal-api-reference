# <img src="https://images.mindcloud.co/apps/icons/twenty_1773953665735.png" alt="Twenty logo" width="28" height="28"> Twenty: Universal API

Manage customer data, workflows, tasks, and dashboards in Twenty

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/twenty/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://twenty.com
- **Vendor API docs:** https://docs.twenty.com/developers/extend/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twenty/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Delete Company](actions/delete-company.md) | delete |  |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dashboard](actions/create-dashboard.md) | create |  |
| [Delete Dashboard](actions/delete-dashboard.md) | delete |  |
| [Get Dashboard](actions/get-dashboard.md) | read |  |
| [List Dashboards](actions/list-dashboards.md) | read |  |
| [Update Dashboard](actions/update-dashboard.md) | update |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Delete Note](actions/delete-note.md) | delete |  |
| [Get Note](actions/get-note.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Object Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Create Object Metadata](actions/create-object-metadata.md) | create |  |
| [Delete Object Metadata](actions/delete-object-metadata.md) | delete |  |
| [Get Object Metadata](actions/get-object-metadata.md) | read |  |
| [List Object Metadata](actions/list-object-metadata.md) | read |  |
| [Update Object Metadata](actions/update-object-metadata.md) | update |  |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create |  |
| [Delete Opportunity](actions/delete-opportunity.md) | delete |  |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |
| [Update Opportunity](actions/update-opportunity.md) | update |  |

### People

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Delete Person](actions/delete-person.md) | delete |  |
| [Get Person](actions/get-person.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [Update Person](actions/update-person.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create |  |
| [Delete Workflow](actions/delete-workflow.md) | delete |  |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |
| [Update Workflow](actions/update-workflow.md) | update |  |

