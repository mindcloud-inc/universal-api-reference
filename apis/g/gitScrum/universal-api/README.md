# <img src="https://images.mindcloud.co/apps/icons/git-scrum_1775084066120.png" alt="GitScrum logo" width="28" height="28"> GitScrum: Universal API

GitScrum is a project management platform for developers and remote teams that exposes workspaces, projects, tasks, sprints, comments, wiki, discussions, notes, clients, invoices, and analytics through a bearer-token REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gitScrum/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gitscrum.com
- **Vendor API docs:** https://docs.gitscrum.com/en/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Authentication](actions/verify-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitScrum/actions/verify-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Refresh Token](actions/refresh-token.md) | read | Retrieves a refreshed access token from GitScrum. |

### Backlog Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Story](actions/get-user-story.md) | read | Retrieves a specific GitScrum user story. |
| [List User Stories](actions/list-user-stories.md) | read | Retrieves a list of GitScrum user stories. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Retrieves a list of GitScrum workflows. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves a list of GitScrum comments. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves details for a specific GitScrum workspace. |
| [Get Workspace Stats](actions/get-workspace-stats.md) | read | Retrieves statistics for the current GitScrum workspace. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves a list of GitScrum workspaces. |
| [Verify Authentication](actions/verify-authentication.md) | read | Retrieves the authenticated GitScrum account details. |

### Epics

| Action | Operation | Description |
| --- | --- | --- |
| [List Epics](actions/list-epics.md) | read | Retrieves a list of GitScrum epics. |

### Estimates

| Action | Operation | Description |
| --- | --- | --- |
| [List Effort Levels](actions/list-effort-levels.md) | read | Retrieves available effort levels from GitScrum. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves a list of GitScrum labels. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Workspace Role](actions/get-my-workspace-role.md) | read | Retrieves your role in a GitScrum workspace. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves members of a GitScrum project. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves details for a specific GitScrum project. |
| [Get Project Stats](actions/get-project-stats.md) | read | Retrieves statistics for a specific GitScrum project. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of GitScrum projects. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds matching records in GitScrum by search query. |

### Sprints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sprint](actions/get-sprint.md) | read | Retrieves details for a specific GitScrum sprint. |
| [Get Sprint KPIs](actions/get-sprint-kpis.md) | read | Retrieves KPI metrics for a GitScrum sprint. |
| [Get Sprint Stats](actions/get-sprint-stats.md) | read | Retrieves statistics for a GitScrum sprint. |
| [List Sprints](actions/list-sprints.md) | read | Retrieves a list of GitScrum sprints. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves details for a specific GitScrum task. |
| [Get Task by Code](actions/get-task-by-code.md) | read | Retrieves a GitScrum task by code. |
| [List My Tasks](actions/list-my-tasks.md) | read | Retrieves your tasks across GitScrum workspaces. |
| [List Task Types](actions/list-task-types.md) | read | Retrieves available task types from GitScrum. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of GitScrum tasks. |
| [List Today's Tasks](actions/list-todays-tasks.md) | read | Retrieves your GitScrum tasks for today. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Project Users](actions/list-available-project-users.md) | read | Retrieves available users for a GitScrum project. |
| [List Project Assignees](actions/list-project-assignees.md) | read | Retrieves assignees for a GitScrum project. |

