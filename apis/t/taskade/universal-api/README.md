# <img src="https://images.mindcloud.co/apps/icons/taskade_1774023920715.png" alt="Taskade logo" width="28" height="28"> Taskade: Universal API

Manage Taskade workspaces, projects, tasks, and AI agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/taskade/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.taskade.com
- **Vendor API docs:** https://docs.taskade.com/docs/apis-and-developer/comprehensive-api-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskade/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent in Folder](actions/create-agent-in-folder.md) | create | Creates a new Taskade agent in a folder. |
| [Generate Agent in Folder](actions/generate-agent-in-folder.md) | create | Generates a Taskade agent from text in a folder. |
| [Get Agent](actions/get-agent.md) | read | Retrieves a single agent from Taskade. |
| [List Folder Agents](actions/list-folder-agents.md) | read | Retrieves agents from a Taskade folder. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Taskade. |

### Agent Knowledge Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project To Agent Knowledge](actions/add-project-to-agent-knowledge.md) | create | Adds a project to a Taskade agent knowledge base. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Folders](actions/list-workspace-folders.md) | read | Retrieves folders from a Taskade workspace. |

### Media File

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Media Files](actions/list-folder-media-files.md) | read | Retrieves media files from a Taskade folder. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Project](actions/copy-project.md) | create | Copies a Taskade project into a folder. |
| [Create Project](actions/create-project.md) | create | Creates a new Taskade project in a folder. |
| [Create Project in Workspace](actions/create-project-in-workspace.md) | create | Creates a new Taskade project in a workspace. |
| [Get Project](actions/get-project.md) | read | Retrieves a single project from Taskade. |
| [List Folder Projects](actions/list-folder-projects.md) | read | Retrieves projects from a Taskade folder. |
| [List My Projects](actions/list-my-projects.md) | read | Retrieves your personal projects from Taskade. |

### Project Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Fields](actions/list-project-fields.md) | read | Retrieves fields from a Taskade project. |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Members](actions/list-project-members.md) | read | Retrieves members from a Taskade project. |

### Project Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Share Link](actions/get-project-share-link.md) | read | Retrieves a share link for a Taskade project. |

### Project Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Project Templates](actions/list-folder-project-templates.md) | read | Retrieves project templates from a Taskade folder. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in a Taskade project. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from a Taskade project. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Retrieves tasks from a Taskade project. |
| [Move Task](actions/move-task.md) | update | Moves a task within a Taskade project. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in a Taskade project. |

### Task Assignee

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Assignees](actions/list-task-assignees.md) | read | Retrieves assignees for a Taskade task. |
| [Update Task Assignees](actions/update-task-assignees.md) | update | Updates assignees for a Taskade task. |

### Task Date

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Date](actions/get-task-date.md) | read | Retrieves date details for a Taskade task. |
| [Update Task Date](actions/update-task-date.md) | update | Updates date details for a Taskade task. |

### Task Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Note](actions/get-task-note.md) | read | Retrieves the note for a Taskade task. |
| [Update Task Note](actions/update-task-note.md) | update | Updates the note for a Taskade task. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from your Taskade account. |

