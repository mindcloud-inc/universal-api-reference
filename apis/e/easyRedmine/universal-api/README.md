# <img src="https://images.mindcloud.co/apps/icons/easy-redmine_1776187550757.png" alt="Easy Redmine logo" width="28" height="28"> Easy Redmine: Universal API

Manage Easy Redmine projects, tasks, users, groups, time entries, memberships, and search through the Easy8 REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyRedmine/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.easyredmine.com
- **Vendor API docs:** https://www.easy8.com/documentation-of-easy8/article/rest-api-specification

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/list-projects/run" \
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

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a custom field from Easy Redmine. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Easy Redmine. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Easy Redmine. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Easy Redmine. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Easy Redmine. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Easy Redmine. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Easy Redmine. |

### Group Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Group](actions/add-user-to-group.md) | update | Adds a user to a group in Easy Redmine. |
| [Remove User From Group](actions/remove-user-from-group.md) | delete | Removes a user from a group in Easy Redmine. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Add Issue To Favorites](actions/add-issue-to-favorites.md) | update | Adds an issue to favorites in Easy Redmine. |
| [Add Issue Watcher](actions/add-issue-watcher.md) | update | Adds a watcher to an issue in Easy Redmine. |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Easy Redmine. |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Easy Redmine. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from Easy Redmine. |
| [List Issues](actions/list-issues.md) | read | Retrieves issues from Easy Redmine. |
| [Remove Issue From Favorites](actions/remove-issue-from-favorites.md) | update | Removes an issue from favorites in Easy Redmine. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Easy Redmine. |

### Issue Watcher

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Issue Watcher](actions/remove-issue-watcher.md) | delete | Removes a watcher from an issue in Easy Redmine. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project To Favorites](actions/add-project-to-favorites.md) | update | Adds a project to favorites in Easy Redmine. |
| [Archive Project](actions/archive-project.md) | update | Archives an existing project in Easy Redmine. |
| [Close Project](actions/close-project.md) | update | Closes an existing project in Easy Redmine. |
| [Create Project](actions/create-project.md) | create | Creates a new project in Easy Redmine. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Easy Redmine. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Easy Redmine. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Easy Redmine. |
| [Remove Project From Favorites](actions/remove-project-from-favorites.md) | update | Removes a project from favorites in Easy Redmine. |
| [Reopen Project](actions/reopen-project.md) | update | Reopens an existing project in Easy Redmine. |
| [Unarchive Project](actions/unarchive-project.md) | update | Unarchives an existing project in Easy Redmine. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Easy Redmine. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Searches for records across Easy Redmine. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Easy Redmine. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Easy Redmine. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Easy Redmine. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Easy Redmine. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Easy Redmine. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create Version](actions/create-version.md) | create | Creates a new version in an Easy Redmine project. |
| [Delete Version](actions/delete-version.md) | delete | Deletes an existing version from Easy Redmine. |
| [Get Version](actions/get-version.md) | read | Retrieves a version from Easy Redmine. |
| [List Versions](actions/list-versions.md) | read | Retrieves versions from Easy Redmine. |
| [Update Version](actions/update-version.md) | update | Updates an existing version in Easy Redmine. |

