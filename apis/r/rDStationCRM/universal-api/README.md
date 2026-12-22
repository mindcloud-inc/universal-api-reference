# <img src="https://images.mindcloud.co/apps/icons/62449537809bb9263d1cdacc-logo2_1773241220600.png" alt="RD Station CRM logo" width="28" height="28"> RD Station CRM: Universal API

Manage RD Station CRM contacts, deals, organizations, tasks, and users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rDStationCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rdstation.com/produtos/crm/
- **Vendor API docs:** https://developers.rdstation.com/reference/crm-v2-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in RD Station CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves contact details from RD Station CRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from RD Station CRM. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in RD Station CRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in RD Station CRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves deal details from RD Station CRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from RD Station CRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in RD Station CRM. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in RD Station CRM. |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from RD Station CRM. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from RD Station CRM. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in RD Station CRM. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves sales pipeline details from RD Station CRM. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves sales pipelines from RD Station CRM. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Source](actions/get-source.md) | read | Retrieves a deal source from RD Station CRM. |
| [List Sources](actions/list-sources.md) | read | Retrieves deal sources from RD Station CRM. |

### Stage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline Stage](actions/get-pipeline-stage.md) | read | Retrieves a sales pipeline stage from RD Station CRM. |
| [List Pipeline Stages](actions/list-pipeline-stages.md) | read | Retrieves stages from a sales pipeline in RD Station CRM. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in RD Station CRM. |
| [Get Task](actions/get-task.md) | read | Retrieves task details from RD Station CRM. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from RD Station CRM. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in RD Station CRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves user details from RD Station CRM. |
| [List Users](actions/list-users.md) | read | Retrieves users from RD Station CRM. |

