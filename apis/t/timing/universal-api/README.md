# <img src="https://images.mindcloud.co/apps/icons/timing_1774011668755.png" alt="Timing logo" width="28" height="28"> Timing: Universal API

Automatic time tracking and reporting for Mac teams and individuals through the Timing Web API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timing/latest
- **Category:** Productivity / Project Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://timingapp.com
- **Vendor API docs:** https://web.timingapp.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timing/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Hierarchy](actions/get-activity-hierarchy.md) | read | Retrieves the activity hierarchy from Timing. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Timing. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project and its children from Timing. |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from Timing. |
| [List Projects Hierarchically](actions/list-projects-hierarchically.md) | read | Retrieves the complete project hierarchy from Timing. |
| [Show Project](actions/show-project.md) | read | Retrieves a specific project from Timing. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Timing. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Report](actions/generate-report.md) | read | Retrieves a time and app usage report from Timing. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves all team records from Timing. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Time Entries](actions/batch-update-time-entries.md) | update | Updates multiple time entries at once in Timing. |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Timing. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Timing. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves all time entries from Timing. |
| [Show Latest Time Entry](actions/show-latest-time-entry.md) | read | Retrieves the latest time entry from Timing. |
| [Show Running Timer](actions/show-running-timer.md) | read | Retrieves the currently running time entry from Timing. |
| [Show Time Entry](actions/show-time-entry.md) | read | Retrieves a time entry from Timing. |
| [Start Timer](actions/start-timer.md) | create | Starts a new timer in Timing, stopping any running timer. |
| [Stop Timer](actions/stop-timer.md) | update | Stops the currently running timer in Timing. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Timing. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves active team members from Timing. |

