# <img src="https://images.mindcloud.co/apps/icons/morningmate_1774966191500.png" alt="Morningmate logo" width="28" height="28"> Morningmate: Universal API

Manage projects, tasks, chat, and team workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/morningmate/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://morningmate.com
- **Vendor API docs:** https://api.morningmate.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Employees](actions/search-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/search-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Private Chat Room URL](actions/get-private-chat-room-url.md) | read | Retrieves a private chat room URL from Morningmate. |
| [Invite Participants to Chat Room](actions/invite-participants-to-chat-room.md) | update | Invites participants to a Morningmate chat room. |

### Chat Room

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat Room](actions/get-chat-room.md) | read | Retrieves a chat room from Morningmate by room ID. |
| [List Chat Rooms](actions/list-chat-rooms.md) | read | Retrieves chat rooms for a Morningmate participant. |

### Division

| Action | Operation | Description |
| --- | --- | --- |
| [List Divisions](actions/list-divisions.md) | read | Retrieves divisions from Morningmate. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from Morningmate by user ID. |
| [Search Employees](actions/search-employees.md) | read | Retrieves employees from Morningmate. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee v2](actions/get-employee-v2.md) | read | Retrieves an employee from Morningmate's v2 API. |
| [List Employees v2](actions/list-employees-v2.md) | read | Retrieves employees from Morningmate's v2 API. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message to Chat Room](actions/send-message-to-chat-room.md) | create | Creates a message in a Morningmate chat room. |

### Notification Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read | Retrieves notification bots from Morningmate. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a post in a Morningmate project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Morningmate. |
| [Create Project Participants](actions/create-project-participants.md) | update | Adds participants to a Morningmate project. |
| [Search Participating Projects](actions/search-participating-projects.md) | read | Retrieves Morningmate projects for a participant. |
| [Search Projects](actions/search-projects.md) | read | Retrieves projects from Morningmate. |

### Project Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Search Project Participants](actions/search-project-participants.md) | read | Retrieves participants for a Morningmate project. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Search SSO Participating Project](actions/search-sso-participating-project.md) | read | Retrieves a Morningmate SSO project for a participant. |
| [Search SSO Participating Projects](actions/search-sso-participating-projects.md) | read | Retrieves Morningmate SSO projects for a participant. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a schedule in a Morningmate project. |

### Sso Key

| Action | Operation | Description |
| --- | --- | --- |
| [Generate RSA Public Key](actions/generate-rsa-public-key.md) | read | Retrieves an RSA public key from Morningmate. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in a Morningmate project. |
| [Create Todo](actions/create-todo.md) | create | Creates a todo in a Morningmate project. |
| [Update Task Status](actions/update-task-status.md) | update | Updates a task status in Morningmate. |

