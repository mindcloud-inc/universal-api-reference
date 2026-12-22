# <img src="https://images.mindcloud.co/apps/icons/echowin_1774455127728.png" alt="echowin logo" width="28" height="28"> echowin: Universal API

Manage contacts, calls, agents, and knowledge in echowin

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/echowin/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://echo.win
- **Vendor API docs:** https://echo.win/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/echowin/actions/list-contacts/run" \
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

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Instructions](actions/get-agent-instructions.md) | read | Retrieves agent instructions from echowin. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from echowin. |
| [Update Agent Instructions](actions/update-agent-instructions.md) | update | Updates agent instructions in echowin. |

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Assignments](actions/add-contact-assignments.md) | create | Adds contact assignments in echowin. |
| [List Contact Assignments](actions/list-contact-assignments.md) | read | Retrieves contact assignments from echowin. |
| [Replace Contact Assignments](actions/replace-contact-assignments.md) | update | Replaces contact assignments in echowin. |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Boards](actions/add-contact-to-boards.md) | create | Adds a contact to boards in echowin. |
| [List Boards](actions/list-boards.md) | read | Retrieves boards from echowin. |
| [Update Contact Boards](actions/update-contact-boards.md) | update | Updates contact boards in echowin. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves a call from echowin. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from echowin. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Contacts](actions/bulk-create-contacts.md) | create | Creates contacts in echowin in bulk. |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in echowin. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from echowin. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from echowin. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from echowin. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in echowin. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Custom Fields](actions/list-contact-custom-fields.md) | read | Retrieves contact custom fields from echowin. |

### Knowledgebase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Knowledgebase](actions/get-agent-knowledgebase.md) | read | Retrieves an agent knowledge base from echowin. |

### Knowledgebase Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Agent Knowledgebase](actions/search-agent-knowledgebase.md) | read | Finds knowledge base entries in echowin by search query. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Note](actions/create-contact-note.md) | create | Creates a contact note in echowin. |
| [List Contact Notes](actions/list-contact-notes.md) | read | Retrieves contact notes from echowin. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in echowin. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from echowin. |

