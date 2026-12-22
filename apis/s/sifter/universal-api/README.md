# <img src="https://images.mindcloud.co/apps/icons/sifter_1774470301671.png" alt="Sifter logo" width="28" height="28"> Sifter: Universal API

Sifter is a simple issue tracker for teams that need straightforward bug and issue tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sifter/latest
- **Category:** Support / Ticketing
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sifterapp.com
- **Vendor API docs:** https://sifterapp.com/developer/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sifter/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Categories](actions/list-project-categories.md) | read | Retrieves categories for a project from Sifter. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment on a Sifter issue. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Sifter. |
| [Get Issue](actions/get-issue.md) | read | Retrieves a specific issue from Sifter. |
| [List Issues](actions/list-issues.md) | read | Retrieves issues for a project from Sifter. |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Milestones](actions/list-project-milestones.md) | read | Retrieves milestones for a project from Sifter. |

### Priority

| Action | Operation | Description |
| --- | --- | --- |
| [List Priorities](actions/list-priorities.md) | read | Retrieves available issue priorities from Sifter. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a specific project from Sifter. |
| [List Projects](actions/list-projects.md) | read | Retrieves accessible open projects from Sifter. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Metadata](actions/get-project-metadata.md) | read | Retrieves detailed project metadata from Sifter. |
| [List All Projects](actions/list-all-projects.md) | read | Retrieves all accessible projects from Sifter. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Statuses](actions/list-project-statuses.md) | read | Retrieves statuses for a project from Sifter. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Sifter. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Project People](actions/list-project-people.md) | read | Retrieves assigned people for a project from Sifter. |

