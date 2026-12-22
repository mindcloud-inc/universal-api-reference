# <img src="https://images.mindcloud.co/apps/icons/images-1_1782333770308.png" alt="Ninety.io logo" width="28" height="28"> Ninety.io: Universal API

Access Ninety issues, to-dos, teams, scorecard measurables, rocks, and milestones through the Ninety Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ninetyio/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ninety.io
- **Vendor API docs:** https://api.public.ninety.io/v1/swagger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Teams](actions/get-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Ninety.io. |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Ninety.io. |
| [Get Issue by Id](actions/get-issue-by-id.md) | read | Retrieves an issue from Ninety.io by ID. |
| [Query Issues](actions/query-issues.md) | read | Retrieves issues from Ninety.io with optional team and interval filters. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Ninety.io. |

### Measurable

| Action | Operation | Description |
| --- | --- | --- |
| [Query Measurables](actions/query-measurables.md) | read | Retrieves measurables from Ninety.io with optional filters. |

### Measurable Note

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Measurable Note](actions/delete-measurable-note.md) | delete | Deletes a measurable note from Ninety.io for a period. |
| [Create or Update Measurable Note](actions/upsert-measurable-note.md) | update | Creates or updates a measurable note in Ninety.io for a period. |

### Measurable Score

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Measurable Score](actions/delete-measurable-score.md) | delete | Deletes a measurable score from Ninety.io for a period. |
| [Create or Update Measurable Score](actions/upsert-measurable-score.md) | update | Creates or updates a measurable score in Ninety.io for a period. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Milestone](actions/create-milestone.md) | create | Creates a new milestone in Ninety.io. |
| [Get Milestone by Id](actions/get-milestone-by-id.md) | read | Retrieves a milestone from Ninety.io by ID. |
| [Update Milestone](actions/update-milestone.md) | update | Updates an existing milestone in Ninety.io. |

### Rock

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rock](actions/create-rock.md) | create | Creates a new rock in Ninety.io. |
| [Delete Rock](actions/delete-rock.md) | delete | Soft-deletes an existing rock in Ninety.io. |
| [Get Rock by Id](actions/get-rock-by-id.md) | read | Retrieves a rock from Ninety.io by ID. |
| [Query Rocks](actions/query-rocks.md) | read | Retrieves rocks from Ninety.io with optional filters. |
| [Update Rock](actions/update-rock.md) | update | Updates an existing rock in Ninety.io. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Teams](actions/get-teams.md) | read | Retrieves teams from Ninety.io. |

### To-do

| Action | Operation | Description |
| --- | --- | --- |
| [Create To-Do](actions/create-todo.md) | create | Creates a new to-do in Ninety.io. |
| [Delete To-Do](actions/delete-todo.md) | delete | Deletes an existing to-do from Ninety.io. |
| [Get To-Do by Id](actions/get-todo-by-id.md) | read | Retrieves a to-do from Ninety.io by ID. |
| [Query To-Dos](actions/query-todos.md) | read | Retrieves to-dos from Ninety.io with optional filters. |
| [Update To-Do](actions/update-todo.md) | update | Updates an existing to-do in Ninety.io. |

