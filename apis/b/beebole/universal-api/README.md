# <img src="https://images.mindcloud.co/apps/icons/beebole_1774295382028.png" alt="Beebole logo" width="28" height="28"> Beebole: Universal API

Track project time, manage approvals, and analyze costs and billing

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/beebole/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://beebole.com
- **Vendor API docs:** https://beebole.com/help/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beebole/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a Company](actions/activate-a-company.md) | update | Activates a company in Beebole. |
| [Create a Company](actions/create-a-company.md) | create | Creates a new company in Beebole. |
| [Deactivate a Company](actions/deactivate-a-company.md) | update | Deactivates a company in Beebole. |
| [Get a Company](actions/get-a-company.md) | read | Retrieves a company from your Beebole account. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from your Beebole account. |
| [Update a Company](actions/update-a-company.md) | update | Updates an existing company in Beebole. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a Person](actions/activate-a-person.md) | update | Activates a person in Beebole. |
| [Create a Person](actions/create-a-person.md) | create | Creates a new person in Beebole. |
| [Deactivate a Person](actions/deactivate-a-person.md) | update | Deactivates a person in Beebole. |
| [Get a Person](actions/get-a-person.md) | read | Retrieves a person from your Beebole account. |
| [List Persons](actions/list-persons.md) | read | Retrieves people from your Beebole account. |
| [Update a Person](actions/update-a-person.md) | update | Updates an existing person in Beebole. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a Project](actions/activate-a-project.md) | update | Activates a project in Beebole. |
| [Create a Project](actions/create-a-project.md) | create | Creates a new project in Beebole. |
| [Deactivate a Project](actions/deactivate-a-project.md) | update | Deactivates a project in Beebole. |
| [Get a Project](actions/get-a-project.md) | read | Retrieves a project from your Beebole account. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Beebole account. |
| [Update a Project](actions/update-a-project.md) | update | Updates an existing project in Beebole. |

### Subproject

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a Subproject](actions/activate-a-subproject.md) | update | Activates a subproject in Beebole. |
| [Create a Subproject](actions/create-a-subproject.md) | create | Creates a new subproject in Beebole. |
| [Deactivate a Subproject](actions/deactivate-a-subproject.md) | update | Deactivates a subproject in Beebole. |
| [Get a Subproject](actions/get-a-subproject.md) | read | Retrieves a subproject from your Beebole account. |
| [List Subprojects](actions/list-subprojects.md) | read | Retrieves subprojects from your Beebole account. |
| [Update a Subproject](actions/update-a-subproject.md) | update | Updates an existing subproject in Beebole. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Activate a Task](actions/activate-a-task.md) | update | Activates a task in Beebole. |
| [Create a Task](actions/create-a-task.md) | create | Creates a new task in Beebole. |
| [Deactivate a Task](actions/deactivate-a-task.md) | update | Deactivates a task in Beebole. |
| [Get a Task](actions/get-a-task.md) | read | Retrieves a task from your Beebole account. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Beebole account. |
| [Update a Task](actions/update-a-task.md) | update | Updates an existing task in Beebole. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Time Entry](actions/approve-time-entry.md) | update | Approves a time entry in Beebole. |
| [Create a Time Entry](actions/create-a-time-entry.md) | create | Creates a new time entry in Beebole. |
| [Delete a Time Entry](actions/delete-a-time-entry.md) | delete | Deletes an existing time entry from Beebole. |
| [Get a Time Entry](actions/get-a-time-entry.md) | read | Retrieves a time entry from your Beebole account. |
| [Get Tasks to Create a Time Entry](actions/get-tasks-to-create-a-time-entry.md) | read | Retrieves tasks for creating a time entry in Beebole. |
| [Get Time Entry Entities](actions/get-time-entry-entities.md) | read | Retrieves available entities for a time entry in Beebole. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from your Beebole account. |
| [Reject Time Entry](actions/reject-time-entry.md) | update | Rejects a time entry in Beebole. |
| [Submit Time Entry](actions/submit-time-entry.md) | update | Submits a time entry for approval in Beebole. |
| [Update a Time Entry](actions/update-a-time-entry.md) | update | Updates an existing time entry in Beebole. |

