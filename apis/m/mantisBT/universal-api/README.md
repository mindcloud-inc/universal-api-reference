# <img src="https://images.mindcloud.co/apps/icons/mantis-bt_1776267873852.png" alt="MantisBT logo" width="28" height="28"> MantisBT: Universal API

MantisBT is an open-source issue tracker for managing bugs, projects, users, filters, and related issue data through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mantisBT/latest
- **Category:** Productivity / Project Management
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mantisbt.org
- **Vendor API docs:** https://github.com/mantisbt/mantisbt/blob/master/api/rest/mantisbt_openapi.yaml

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My User Info](actions/get-my-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mantisBT/actions/get-my-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Configuration Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Configuration Options](actions/get-configuration-options.md) | read | Retrieves configuration options from MantisBT by key. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in MantisBT. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from MantisBT by ID. |
| [Get Issues](actions/get-issues.md) | read | Retrieves issues from your MantisBT workspace. |
| [Monitor Issue](actions/monitor-issue.md) | update | Adds monitoring to an issue in MantisBT. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in MantisBT. |

### Issue Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue Note](actions/create-issue-note.md) | create | Creates a new issue note in MantisBT. |
| [Delete Issue Note](actions/delete-issue-note.md) | delete | Deletes an issue note from MantisBT. |

### Localized String

| Action | Operation | Description |
| --- | --- | --- |
| [Get Localized Strings](actions/get-localized-strings.md) | read | Retrieves localized strings from MantisBT by key. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from MantisBT by ID. |
| [Get Projects](actions/get-projects.md) | read | Retrieves available projects from the MantisBT workspace. |

### Project Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Version](actions/create-project-version.md) | create | Creates a new project version in MantisBT. |
| [Delete Project Version](actions/delete-project-version.md) | delete | Deletes a project version from MantisBT. |
| [Get Project Version](actions/get-project-version.md) | read | Retrieves a project version from MantisBT. |
| [Get Project Versions](actions/get-project-versions.md) | read | Retrieves project versions from a MantisBT project. |
| [Update Project Version](actions/update-project-version.md) | update | Updates an existing project version in MantisBT. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My User Info](actions/get-my-user-info.md) | read | Retrieves the current user from MantisBT. |
| [Get Project Handlers](actions/get-project-handlers.md) | read | Retrieves available project handlers from MantisBT. |
| [Get Project Users](actions/get-project-users.md) | read | Retrieves project users from a MantisBT project. |
| [Get User](actions/get-user.md) | read | Retrieves a user from MantisBT by ID. |
| [Get User By Username](actions/get-user-by-username.md) | read | Finds a user in MantisBT by username. |

