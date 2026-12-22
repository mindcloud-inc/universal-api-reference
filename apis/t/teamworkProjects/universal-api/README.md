# <img src="https://images.mindcloud.co/apps/icons/teamwork-projects_1778006152702.png" alt="Teamwork Projects logo" width="28" height="28"> Teamwork Projects: Universal API

Connect to Teamwork.com Projects to read and manage projects, tasks, task lists, milestones, comments, people, companies, tags, time entries, project updates, and related project work records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teamworkProjects/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.teamwork.com/
- **Vendor API docs:** https://apidocs.teamwork.com/docs/teamwork

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Project Task List Report](actions/generate-project-task-list-report.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamworkProjects/actions/generate-project-task-list-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

## Actions (24)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves all comments from Teamwork Projects. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves comments for a task from Teamwork Projects. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves all companies from Teamwork Projects. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves all messages from Teamwork Projects. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Milestones](actions/list-milestones.md) | read | Retrieves all milestones from Teamwork Projects. |

### Notebook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notebook](actions/get-notebook.md) | read | Retrieves detailed notebook information from Teamwork Projects. |
| [List Notebooks](actions/list-notebooks.md) | read | Retrieves all notebooks from Teamwork Projects. |

### Notebook Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Notebook Versions](actions/list-notebook-versions.md) | read | Retrieves notebook versions from Teamwork Projects. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [List People](actions/list-people.md) | read | Retrieves all people from Teamwork Projects. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves detailed project information from Teamwork Projects. |
| [List Projects](actions/list-projects.md) | read | Retrieves all projects from Teamwork Projects. |
| [List Sample Projects](actions/list-sample-projects.md) | read | Retrieves sample projects from Teamwork Projects. |

### Project Task List Report

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Project Task List Report](actions/generate-project-task-list-report.md) | read | Generates a project task list report in Teamwork Projects. |

### Project Update

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Updates](actions/list-project-updates.md) | read | Retrieves project updates from Teamwork Projects. |

### Risk

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Risks](actions/list-project-risks.md) | read | Retrieves project risks from Teamwork Projects. |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [List Skills](actions/list-skills.md) | read | Retrieves all skills from Teamwork Projects. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves all tags from Teamwork Projects. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves detailed task information from Teamwork Projects. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves tasks for a project from Teamwork Projects. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all tasks from Teamwork Projects. |

### Task List

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists from Teamwork Projects. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Time Entries](actions/list-task-time-entries.md) | read | Retrieves time entries for a task from Teamwork Projects. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Teamwork Projects. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves all timesheets from Teamwork Projects. |

