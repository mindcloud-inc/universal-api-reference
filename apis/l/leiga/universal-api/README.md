# <img src="https://images.mindcloud.co/apps/icons/images_1775504454039.jpeg" alt="Leiga logo" width="28" height="28"> Leiga: Universal API

Leiga is an AI-powered project management platform for projects, issues, sprints, workflows, comments, and related team operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leiga/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leiga.com
- **Vendor API docs:** https://share.apidog.com/5a741107-c211-410f-880c-048d1917c984

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Leiga. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Leiga for an issue. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Leiga. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Leiga by project ID. |
| [Get Project by Project Key](actions/get-project-by-project-key.md) | read | Retrieves a project from Leiga by project key. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Leiga. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Leiga. |

### Sprints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sprint](actions/create-sprint.md) | create | Creates a new sprint in Leiga. |
| [Get Sprint](actions/get-sprint.md) | read | Retrieves detailed sprint information from Leiga. |
| [List Project Sprints](actions/list-project-sprints.md) | read | Retrieves sprints for a project in Leiga. |
| [Update Sprint](actions/update-sprint.md) | update | Updates an existing sprint in Leiga. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List State Transitions](actions/list-state-transitions.md) | read | Retrieves available state transitions from Leiga. |

### Subtasks

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Add Subtasks](actions/batch-add-subtasks.md) | create | Creates multiple new subtasks in Leiga. |
| [List Subtasks](actions/list-subtasks.md) | read | Retrieves subtasks from Leiga for an issue. |
| [Remove Subtask](actions/remove-subtask.md) | delete | Deletes an existing subtask from Leiga. |
| [Update Subtask](actions/update-subtask.md) | update | Updates an existing subtask in Leiga. |
| [Update Subtask Status](actions/update-subtask-status.md) | update | Updates a subtask status in Leiga. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Add Issue Relation](actions/add-issue-relation.md) | create | Creates an issue relation in Leiga. |
| [Batch Add Issue](actions/batch-add-issue.md) | create | Creates multiple new issues in Leiga. |
| [Batch Update Issue](actions/batch-update-issue.md) | update | Updates multiple existing issues in Leiga. |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Leiga. |
| [Get Issue by Issue Number](actions/get-issue-by-issue-number.md) | read | Retrieves an issue from Leiga by issue number. |
| [Get Issue Detail V2](actions/get-issue-detail-v2.md) | read | Retrieves detailed issue information from Leiga. |
| [Get Issue Field Detail](actions/get-issue-field-detail.md) | read | Retrieves issue field details from Leiga. |
| [Get Issue Scheme](actions/get-issue-scheme.md) | read | Retrieves an issue scheme from Leiga. |
| [List Issue Fields](actions/list-issue-fields.md) | read | Retrieves a list of issue fields from Leiga. |
| [List Issue Relations](actions/list-issue-relations.md) | read | Retrieves issue relations for an issue in Leiga. |
| [List Issue Select Options](actions/list-issue-select-options.md) | read | Retrieves selectable issue field options from Leiga. |
| [List Issue Types](actions/list-issue-types.md) | read | Retrieves a list of issue types from Leiga. |
| [List Project Issue Filter Fields](actions/list-project-issue-filter-fields.md) | read | Retrieves issue filter fields for a project in Leiga. |
| [Remove Issue](actions/remove-issue.md) | delete | Deletes an existing issue from Leiga. |
| [Remove Issue Relation](actions/remove-issue-relation.md) | delete | Deletes an existing issue relation from Leiga. |
| [Search Issues](actions/search-issues.md) | read | Finds issues in Leiga using paginated project filters. |
| [Search Issues V2](actions/search-issues-v2.md) | read | Finds issues in Leiga using structured project filters. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Leiga. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Members](actions/add-project-members.md) | create | Adds members to a project in Leiga. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Leiga with pagination. |
| [Remove Project Members](actions/remove-project-members.md) | delete | Removes members from a project in Leiga. |
| [Update Project Member Roles](actions/update-project-member-roles.md) | update | Updates project member roles in Leiga. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Workflows](actions/list-project-workflows.md) | read | Retrieves workflows for a project in Leiga. |

