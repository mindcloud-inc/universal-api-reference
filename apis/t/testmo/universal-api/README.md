# <img src="https://images.mindcloud.co/apps/icons/testmo_1777036887110.png" alt="Testmo logo" width="28" height="28"> Testmo: Universal API

Manage Testmo projects, users, milestones, test runs, sessions, automation runs, cases, folders, and related QA workflows through the Testmo REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/testmo/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.testmo.com/
- **Vendor API docs:** https://docs.testmo.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testmo/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [List Case Attachments](actions/list-case-attachments.md) | read | Retrieves attachments for a test case in Testmo. |

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [List Cases](actions/list-cases.md) | read | Retrieves cases for a project in Testmo. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [List Automation Sources](actions/list-automation-sources.md) | read | Retrieves automation sources for a project in Testmo. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders for a project in Testmo. |

### Milestones

| Action | Operation | Description |
| --- | --- | --- |
| [Get Milestone](actions/get-milestone.md) | read | Retrieves milestone details from Testmo by ID. |
| [List Milestones](actions/list-milestones.md) | read | Retrieves milestones for a project in Testmo. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves project details from Testmo by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves all accessible projects from Testmo. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read | Retrieves session details from Testmo by ID. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions for a project in Testmo. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Automation Run](actions/complete-automation-run.md) | update | Marks an automation run as completed in Testmo. |
| [Create Automation Run](actions/create-automation-run.md) | create | Creates a new automation run in Testmo. |
| [Get Automation Run](actions/get-automation-run.md) | read | Retrieves automation run details from Testmo by ID. |
| [Get Run](actions/get-run.md) | read | Retrieves run details from Testmo by ID. |
| [List Automation Runs](actions/list-automation-runs.md) | read | Retrieves automation runs for a project in Testmo. |
| [List Runs](actions/list-runs.md) | read | Retrieves runs for a project in Testmo. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Testmo. |
| [Get User](actions/get-user.md) | read | Retrieves user details from Testmo by ID. |
| [List Project Users](actions/list-project-users.md) | read | Retrieves users for a project in Testmo. |
| [List Users](actions/list-users.md) | read | Retrieves all available users from Testmo. |

