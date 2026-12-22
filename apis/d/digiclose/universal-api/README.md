# <img src="https://images.mindcloud.co/apps/icons/digiclose-icon_1782393207148.png" alt="Digiclose logo" width="28" height="28"> Digiclose: Universal API

Manage contacts, pipelines, tasks, and deals in Digiclose

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digiclose/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://digiclose.ai
- **Vendor API docs:** https://app.digiclose.ai/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Field Definitions](actions/get-contact-field-definitions.md) | read |  |

### Contact Notice

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Notices](actions/list-contact-notices.md) | read |  |

### Deal Phase

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Deal Phases](actions/list-pipeline-deal-phases.md) | read |  |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read |  |
| [List Pipelines](actions/list-pipelines.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [List Recent Products](actions/list-recent-products.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Contact Tasks](actions/list-contact-tasks.md) | read |  |
| [List Recent Tasks](actions/list-recent-tasks.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |

### Task Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Category](actions/create-task-category.md) | create |  |
| [List Task Categories](actions/list-task-categories.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create |  |
| [Get Team](actions/get-team.md) | read |  |
| [List Teams](actions/list-teams.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

