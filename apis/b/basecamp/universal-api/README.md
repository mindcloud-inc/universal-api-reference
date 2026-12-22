# <img src="https://images.mindcloud.co/apps/icons/icon_1773154958886.jpeg" alt="Basecamp logo" width="28" height="28"> Basecamp: Universal API

Manage projects, messages, schedules, and files in Basecamp

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/basecamp/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://basecamp.com
- **Vendor API docs:** https://github.com/basecamp/bc3-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authorization](actions/get-authorization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/basecamp/actions/get-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authorization](actions/get-authorization.md) | read | Retrieves authorization details and accessible accounts from Basecamp. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in a Basecamp vault. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Basecamp. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from a Basecamp vault. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message on a Basecamp message board. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Basecamp. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from a Basecamp message board. |

### Message Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Board](actions/get-message-board.md) | read | Retrieves a message board from Basecamp. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Basecamp. |
| [List People](actions/list-people.md) | read | Retrieves all people from Basecamp. |
| [List Project People](actions/list-project-people.md) | read | Retrieves people for a project in Basecamp. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Basecamp. |
| [List Projects](actions/list-projects.md) | read | Retrieves all visible projects from Basecamp. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [List Recordings](actions/list-recordings.md) | read | Retrieves recordings from Basecamp. |
| [Search Recordings](actions/search-recordings.md) | read | Finds recordings in Basecamp by search query. |

### Todo

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Todo](actions/complete-todo.md) | update | Marks a to-do as completed in Basecamp. |
| [Create Todo](actions/create-todo.md) | create | Creates a new to-do in a Basecamp to-do list. |
| [Get Todo](actions/get-todo.md) | read | Retrieves a to-do from Basecamp. |
| [List Todos](actions/list-todos.md) | read | Retrieves to-dos from a Basecamp to-do list. |

### Todolist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Todolist](actions/create-todolist.md) | create | Creates a new to-do list in a Basecamp to-do set. |
| [Get Todolist](actions/get-todolist.md) | read | Retrieves a to-do list from Basecamp. |
| [List Todolists](actions/list-todolists.md) | read | Retrieves to-do lists from a Basecamp to-do set. |

### Todoset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Todoset](actions/get-todoset.md) | read | Retrieves a to-do set from Basecamp. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [List Uploads](actions/list-uploads.md) | read | Retrieves uploads from a Basecamp vault. |

