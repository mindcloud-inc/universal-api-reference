# <img src="https://images.mindcloud.co/apps/icons/favicon-8_1775075764396.png" alt="NextLead logo" width="28" height="28"> NextLead: Universal API

Simple CRM for contact management, marketing campaigns, sales pipelines, and automations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nextLead/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nextlead.app/
- **Vendor API docs:** https://dashboard.nextlead.app/en/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Identify Organization](actions/identify-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/identify-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new task in NextLead. |

### Action Column

| Action | Operation | Description |
| --- | --- | --- |
| [List Action Columns](actions/list-action-columns.md) | read | Retrieves action stage columns from NextLead. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Find Contact](actions/find-contact.md) | read | Finds a contact in NextLead by email or LinkedIn. |

### Conversion Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversion Statuses](actions/list-conversion-statuses.md) | read | Retrieves available conversion statuses from NextLead. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves available contact custom fields from NextLead. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new audience list form in NextLead. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from NextLead by list ID. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read | Retrieves audience lists with details from NextLead. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Identify Organization](actions/identify-organization.md) | read | Verifies your API key and retrieves your NextLead organization. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale](actions/create-sale.md) | create | Creates a new sales deal in NextLead. |

### Sales Column

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Columns](actions/list-sales-columns.md) | read | Retrieves sales stage columns from NextLead. |

### Structure

| Action | Operation | Description |
| --- | --- | --- |
| [Create Structure](actions/create-structure.md) | create | Creates a new structure in NextLead. |
| [Delete Structure](actions/delete-structure.md) | delete | Deletes an existing structure from NextLead. |
| [Edit Structure](actions/edit-structure.md) | update | Updates an existing structure in NextLead. |
| [List Structures](actions/list-structures.md) | read | Retrieves all organization structures from NextLead. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves your organization's team members from NextLead. |

