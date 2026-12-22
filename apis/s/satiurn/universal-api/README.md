# <img src="https://images.mindcloud.co/apps/icons/satiurn_1776355728333.png" alt="Satiurn logo" width="28" height="28"> Satiurn: Universal API

Manage contacts, proposals, projects, tasks, and finances

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/satiurn/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.satiurn.com/
- **Vendor API docs:** https://docs.satiurn.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Labels](actions/get-labels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satiurn/actions/get-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Create Board](actions/create-board.md) | create | Creates a new board in Satiurn. |
| [Get Board](actions/get-board.md) | read | Retrieves a board from Satiurn. |
| [Get Boards](actions/get-boards.md) | read | Retrieves boards from Satiurn. |
| [Update Board](actions/update-board.md) | update | Updates an existing board in Satiurn. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Entities](actions/get-calendar-entities.md) | read | Retrieves calendar entities from Satiurn. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new finance category in Satiurn. |
| [Get Categories](actions/get-categories.md) | read | Retrieves finance categories from Satiurn. |
| [Update Category](actions/update-category.md) | update | Updates an existing finance category in Satiurn. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Satiurn. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Satiurn. |
| [Get Resources](actions/get-resources.md) | read | Retrieves resources from Satiurn. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Satiurn. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Satiurn. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from Satiurn. |
| [Get Issues](actions/get-issues.md) | read | Retrieves issues from Satiurn. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Satiurn. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Satiurn. |
| [Get Labels](actions/get-labels.md) | read | Retrieves labels from Satiurn. |
| [Update Label](actions/update-label.md) | update | Updates an existing label in Satiurn. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reminder](actions/create-reminder.md) | create | Creates a new reminder in Satiurn. |
| [Get Reminder](actions/get-reminder.md) | read | Retrieves a reminder from Satiurn. |
| [Update Reminder](actions/update-reminder.md) | update | Updates an existing reminder in Satiurn. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline](actions/create-pipeline.md) | create | Creates a new pipeline in Satiurn. |
| [Get Pipelines](actions/get-pipelines.md) | read | Retrieves pipelines from Satiurn. |
| [Update Pipeline](actions/update-pipeline.md) | update | Updates an existing pipeline in Satiurn. |

### Proposals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Proposal](actions/create-proposal.md) | create | Creates a new proposal in Satiurn. |
| [Get Proposal](actions/get-proposal.md) | read | Retrieves a proposal from Satiurn. |
| [Get Proposals](actions/get-proposals.md) | read | Retrieves proposals from Satiurn. |
| [Update Proposal](actions/update-proposal.md) | update | Updates an existing proposal in Satiurn. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stadium](actions/create-stadium.md) | create | Creates a new stadium in Satiurn. |
| [Get Stadiums](actions/get-stadiums.md) | read | Retrieves stadiums from Satiurn. |
| [Update Stadium](actions/update-stadium.md) | update | Updates an existing stadium in Satiurn. |

### Subtasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subtask](actions/get-subtask.md) | read | Retrieves a subtask from Satiurn. |
| [Get Subtasks](actions/get-subtasks.md) | read | Retrieves subtasks from Satiurn. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Satiurn. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Satiurn. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Satiurn. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Movement](actions/create-movement.md) | create | Creates a new financial movement in Satiurn. |
| [Get Movement](actions/get-movement.md) | read | Retrieves a financial movement from Satiurn. |
| [Update Movement](actions/update-movement.md) | update | Updates an existing financial movement in Satiurn. |

