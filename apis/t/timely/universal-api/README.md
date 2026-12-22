# <img src="https://images.mindcloud.co/apps/icons/timely_1774893805269.png" alt="Timely logo" width="28" height="28"> Timely: Universal API

The Timely API allows you to integrate time tracking into your applications and workflows. Use it to sync projects, log time entries, export reports, and automate time management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timely/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.timely.com
- **Vendor API docs:** https://developer.timely.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Token Info](actions/get-current-token-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timely/actions/get-current-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Token Info](actions/get-current-token-info.md) | read | Retrieves details about the current OAuth access token from Timely. |

### Client Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Timely. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Timely. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Timely. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Timely. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Timely. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Timely. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Timely. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Timely. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Timely. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Reports](actions/filter-reports.md) | read | Retrieves filtered reports from Timely. |
| [Get Report Totals](actions/get-report-totals.md) | read | Retrieves report totals from Timely. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in Timely. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Timely. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Timely. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Timely. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Timely. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Timely. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Timely. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Timely. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Timely. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Timely. |

### Task Summary Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Summaries](actions/list-task-summaries.md) | read | Retrieves task summaries from Timely. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a time entry in Timely. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Timely. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Timely. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Timely. |
| [Start Time Entry Timer](actions/start-time-entry-timer.md) | update | Starts the timer for an existing time entry in Timely. |
| [Stop Time Entry Timer](actions/stop-time-entry-timer.md) | update | Stops the timer for an existing time entry in Timely. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Timely. |

### Time Entry Import Job

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Import Time Entries](actions/bulk-import-time-entries.md) | create | Creates a bulk import job for time entries in Timely. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Timely. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Timely. |
| [Invite User](actions/invite-user.md) | create | Invites a user to Timely. |
| [List Users](actions/list-users.md) | read | Retrieves users from Timely. |
| [Search Users](actions/search-users.md) | read | Finds users in Timely. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Timely. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Timely. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Timely. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Timely. |

