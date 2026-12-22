# <img src="https://images.mindcloud.co/apps/icons/uspacy_1774560460261.png" alt="Uspacy logo" width="28" height="28"> Uspacy: Universal API

Manage CRM, tasks, webhooks, and team activity in Uspacy

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uspacy/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uspacy.com
- **Vendor API docs:** https://uspacy.readme.io/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Self Profile](actions/get-self-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/get-self-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in Uspacy. |
| [List Activities](actions/list-activities.md) | read | Retrieves all activity records from Uspacy. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Uspacy. |
| [List Comments](actions/list-comments.md) | read | Retrieves all comment records from Uspacy. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves all company records from Uspacy. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contact records from Uspacy. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Entities](actions/list-crm-entities.md) | read | Retrieves available CRM entity types from Uspacy. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [List Deals](actions/list-deals.md) | read | Retrieves all deal records from Uspacy. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Entity Item](actions/create-crm-entity-item.md) | create | Creates a new CRM entity item in Uspacy. |
| [Get CRM Entity Item](actions/get-crm-entity-item.md) | read | Retrieves a CRM entity item from Uspacy. |
| [List CRM Entity Items](actions/list-crm-entity-items.md) | read | Retrieves CRM entity items from Uspacy. |
| [Search Workspace Data](actions/search-workspace-data.md) | read | Finds matching workspace data in Uspacy. |
| [Update CRM Entity Item](actions/update-crm-entity-item.md) | update | Updates an existing CRM entity item in Uspacy. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Stages](actions/list-task-stages.md) | read | Retrieves task stage records from Uspacy. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Uspacy. |
| [Get Task](actions/get-task.md) | read | Retrieves a task record from Uspacy. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all task records from Uspacy. |
| [Move Task To Stage](actions/move-task-to-stage.md) | update | Moves a task to a Uspacy stage. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Uspacy. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Self Profile](actions/get-self-profile.md) | read | Retrieves the authenticated user profile from Uspacy. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves all workspace users from Uspacy. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Outgoing Webhook](actions/create-outgoing-webhook.md) | create | Creates a new outgoing webhook in Uspacy. |
| [List Outgoing Webhooks](actions/list-outgoing-webhooks.md) | read | Retrieves outgoing webhook entries from Uspacy. |
| [Toggle Outgoing Webhook Status](actions/toggle-outgoing-webhook-status.md) | update | Updates an outgoing webhook status in Uspacy. |

