# <img src="https://images.mindcloud.co/apps/icons/runrunit_1774361786013.png" alt="Runrun.it logo" width="28" height="28"> Runrun.it: Universal API

Manage Runrun.it tasks, projects, teams, and work tracking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/runrunit/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://runrun.it
- **Vendor API docs:** https://runrun.it/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runrunit/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Runrun.it. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Runrun.it. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Runrun.it. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Runrun.it. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Runrun.it. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Runrun.it. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves comments for a task in Runrun.it. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Change Project Board Stage](actions/change-project-board-stage.md) | update | Updates a project's board stage in Runrun.it. |
| [Clone Project](actions/clone-project.md) | create | Creates a new project by cloning a Runrun.it project. |
| [Create Project](actions/create-project.md) | create | Creates a new project in Runrun.it. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Runrun.it. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Runrun.it. |

### Project Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Group](actions/get-project-group.md) | read | Retrieves a project group from Runrun.it. |
| [List Project Groups](actions/list-project-groups.md) | read | Retrieves project groups from Runrun.it. |

### Project Subgroup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Sub Group](actions/get-project-sub-group.md) | read | Retrieves a project subgroup from Runrun.it. |
| [List Project Sub Groups](actions/list-project-sub-groups.md) | read | Retrieves project subgroups from Runrun.it. |

### Project User

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Users](actions/list-project-users.md) | read | Retrieves users related to a project in Runrun.it. |

### Subtask

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Subtasks](actions/list-task-subtasks.md) | read | Retrieves subtasks for a task in Runrun.it. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Search Tags](actions/search-tags.md) | read | Finds tags in Runrun.it. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Runrun.it. |
| [Deliver Task](actions/deliver-task.md) | update | Delivers a task in Runrun.it. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Runrun.it. |
| [Move Task To Project](actions/move-task-to-project.md) | update | Updates a task's project in Runrun.it. |
| [Pause Task](actions/pause-task.md) | update | Pauses a task in Runrun.it. |
| [Reopen Task](actions/reopen-task.md) | update | Reopens a task in Runrun.it. |
| [Search Tasks](actions/search-tasks.md) | read | Finds tasks in Runrun.it. |
| [Start Task](actions/start-task.md) | update | Starts a task in Runrun.it. |

### Task Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Type](actions/get-task-type.md) | read | Retrieves a task type from Runrun.it. |
| [List Task Types](actions/list-task-types.md) | read | Retrieves task types from Runrun.it. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in Runrun.it. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Runrun.it. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Runrun.it. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in Runrun.it. |

### Team Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Team](actions/add-user-to-team.md) | update | Adds a user to a team in Runrun.it. |
| [Remove User From Team](actions/remove-user-from-team.md) | update | Removes a user from a team in Runrun.it. |

### Time Worked

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Worked](actions/list-time-worked.md) | read | Retrieves time worked reports from Runrun.it. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Runrun.it. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Runrun.it. |
| [List Users](actions/list-users.md) | read | Retrieves users from Runrun.it. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Runrun.it. |

