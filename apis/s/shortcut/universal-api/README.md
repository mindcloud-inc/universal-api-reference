# <img src="https://images.mindcloud.co/apps/icons/shortcut_1773760808855.png" alt="Shortcut logo" width="28" height="28"> Shortcut: Universal API

Manage stories, epics, projects, and workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shortcut/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shortcut.com
- **Vendor API docs:** https://developer.shortcut.com/api/rest/v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Epic Comments](actions/list-epic-comments.md) | read |  |
| [List Story Comments](actions/list-story-comments.md) | read |  |

### Epic

| Action | Operation | Description |
| --- | --- | --- |
| [Create Epic](actions/create-epic.md) | create |  |
| [Get Epic](actions/get-epic.md) | read |  |
| [List Epics](actions/list-epics.md) | read |  |
| [List Milestone Epics](actions/list-milestone-epics.md) | read |  |
| [List Objective Epics](actions/list-objective-epics.md) | read |  |
| [Update Epic](actions/update-epic.md) | update |  |

### Epic Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Epic Comment](actions/create-epic-comment.md) | create |  |
| [Update Epic Comment](actions/update-epic-comment.md) | update |  |

### Iteration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Iteration](actions/create-iteration.md) | create |  |
| [Get Iteration](actions/get-iteration.md) | read |  |
| [List Iterations](actions/list-iterations.md) | read |  |
| [Update Iteration](actions/update-iteration.md) | update |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Member Info](actions/get-current-member-info.md) | read |  |
| [Get Member](actions/get-member.md) | read |  |
| [List Members](actions/list-members.md) | read |  |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Milestone](actions/create-milestone.md) | create |  |
| [Get Milestone](actions/get-milestone.md) | read |  |
| [List Milestones](actions/list-milestones.md) | read |  |
| [Update Milestone](actions/update-milestone.md) | update |  |

### Objective

| Action | Operation | Description |
| --- | --- | --- |
| [Create Objective](actions/create-objective.md) | create |  |
| [Get Objective](actions/get-objective.md) | read |  |
| [List Objectives](actions/list-objectives.md) | read |  |
| [Update Objective](actions/update-objective.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Create Story](actions/create-story.md) | create |  |
| [Get Story](actions/get-story.md) | read |  |
| [List Epic Stories](actions/list-epic-stories.md) | read |  |
| [List Iteration Stories](actions/list-iteration-stories.md) | read |  |
| [List Project Stories](actions/list-project-stories.md) | read |  |
| [Search Stories](actions/search-stories.md) | read |  |
| [Update Story](actions/update-story.md) | update |  |

### Story Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Story Comment](actions/create-story-comment.md) | create |  |
| [Update Story Comment](actions/update-story-comment.md) | update |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |

