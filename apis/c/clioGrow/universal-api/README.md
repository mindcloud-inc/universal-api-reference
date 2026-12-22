# <img src="https://images.mindcloud.co/apps/icons/clio-grow-icon-filled-256_1782762061813.png" alt="Clio Grow logo" width="28" height="28"> Clio Grow: Universal API

Clio Grow is Clio's legal intake and CRM API for contacts, inbox leads, matters, notes, users, and custom intake workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clioGrow/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clio.com/grow/
- **Vendor API docs:** https://docs.developers.clio.com/clio-grow/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Contact Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create |  |
| [List Contact Notes](actions/list-contact-notes.md) | read |  |

### Custom Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Action](actions/create-custom-action.md) | create |  |
| [List Custom Actions](actions/list-custom-actions.md) | read |  |

### Inbox Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Lead](actions/create-inbox-lead.md) | create |  |
| [Get Inbox Lead](actions/get-inbox-lead.md) | read |  |
| [List Inbox Leads](actions/list-inbox-leads.md) | read |  |

### Matter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Matter](actions/get-matter.md) | read |  |
| [List Matters](actions/list-matters.md) | read |  |

### Matter Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Matter Note](actions/create-matter-note.md) | create |  |
| [List Matter Notes](actions/list-matter-notes.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

