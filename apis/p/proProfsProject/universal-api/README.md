# <img src="https://images.mindcloud.co/apps/icons/proprofs-project-icon_1775570983603.png" alt="ProProfs Project logo" width="28" height="28"> ProProfs Project: Universal API

Access projects, tasks, subtasks, time entries, comments, files, events, clients, contacts, and webhook subscriptions in ProProfs Project through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/proProfsProject/latest
- **Category:** Productivity / Project Management
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.proprofsproject.com/
- **Vendor API docs:** https://help.proprofsproject.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company](actions/get-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proProfsProject/actions/get-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (46)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in ProProfs Project. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from ProProfs Project. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from ProProfs Project. |
| [List Clients](actions/list-clients.md) | read | Retrieves a list of clients from ProProfs Project. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in ProProfs Project. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in ProProfs Project. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from ProProfs Project. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from ProProfs Project. |
| [List Comments](actions/list-comments.md) | read | Retrieves a list of comments from ProProfs Project. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from ProProfs Project. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in ProProfs Project. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from ProProfs Project. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from ProProfs Project. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from ProProfs Project. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in ProProfs Project. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in ProProfs Project. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from ProProfs Project. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from ProProfs Project. |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from ProProfs Project. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in ProProfs Project. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves a list of files from ProProfs Project. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in ProProfs Project. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from ProProfs Project. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from ProProfs Project. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from ProProfs Project. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in ProProfs Project. |

### Subtask

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subtask](actions/create-subtask.md) | create | Creates a new subtask in ProProfs Project. |
| [Delete Subtask](actions/delete-subtask.md) | delete | Deletes an existing subtask from ProProfs Project. |
| [Get Subtask](actions/get-subtask.md) | read | Retrieves a subtask from ProProfs Project. |
| [List Subtasks](actions/list-subtasks.md) | read | Retrieves a list of subtasks from ProProfs Project. |
| [Update Subtask](actions/update-subtask.md) | update | Updates an existing subtask in ProProfs Project. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in ProProfs Project. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from ProProfs Project. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from ProProfs Project. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from ProProfs Project. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in ProProfs Project. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves a list of teams from ProProfs Project. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in ProProfs Project. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from ProProfs Project. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from ProProfs Project. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves a list of time entries from ProProfs Project. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in ProProfs Project. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from ProProfs Project. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from ProProfs Project. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in ProProfs Project. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from ProProfs Project. |

