# <img src="https://images.mindcloud.co/apps/icons/images-3_1774362848270.png" alt="Endear logo" width="28" height="28"> Endear: Universal API

Endear is a retail CRM and clienteling platform for customer profiles, conversations, notes, tasks, teams, users, and external customer or catalog sync through its GraphQL Admin API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/endear/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.endearhq.com
- **Vendor API docs:** https://docs.endearhq.com/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Current Integration](actions/current-integration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/endear/actions/current-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Current Brand](actions/current-brand.md) | read |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [Search Conversations](actions/search-conversations.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Users To Customer](actions/assign-users-to-customer.md) | update |  |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customers By External IDs](actions/get-customers-by-external-ids.md) | read |  |
| [Search Customers](actions/search-customers.md) | read |  |
| [Unassign Users From Customer](actions/unassign-users-from-customer.md) | update |  |
| [Update Customer](actions/update-customer.md) | update |  |
| [Update Customer Field Attributes](actions/update-customer-field-attributes.md) | update |  |

### Customer Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Field](actions/create-customer-field.md) | create |  |
| [Get Customer Fields By IDs](actions/get-customer-fields-by-ids.md) | read |  |
| [Get Customer Fields By Keys](actions/get-customer-fields-by-keys.md) | read |  |
| [List Customer Fields](actions/list-customer-fields.md) | read |  |

### Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drafts By IDs](actions/get-drafts-by-ids.md) | read |  |
| [Search Drafts](actions/search-drafts.md) | read |  |

### External Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upsert External Customers](actions/bulk-upsert-external-customers.md) | update |  |

### External Product

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Upsert External Products](actions/bulk-upsert-external-products.md) | update |  |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Current Integration](actions/current-integration.md) | read |  |
| [Get Integration](actions/get-integration.md) | read |  |
| [List Integrations](actions/list-integrations.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |
| [Search Messages](actions/search-messages.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Get Note](actions/get-note.md) | read |  |
| [Search Notes](actions/search-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Note Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note Comment](actions/create-note-comment.md) | create |  |
| [Update Note Comment](actions/update-note-comment.md) | update |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Users To Task](actions/assign-users-to-task.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [Search Tasks](actions/search-tasks.md) | read |  |
| [Unassign Users From Task](actions/unassign-users-from-task.md) | update |  |
| [Update Task](actions/update-task.md) | update |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read |  |
| [List Teams](actions/list-teams.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

