# <img src="https://images.mindcloud.co/apps/icons/jira-software_1776890925197.png" alt="Jira Software Cloud logo" width="28" height="28"> Jira Software Cloud: Universal API

Jira Software Cloud integration for issues, comments, projects, users, and related Jira REST workflows using Atlassian OAuth 2.0.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jiraSoftwareCloud/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.atlassian.com/software/jira
- **Vendor API docs:** https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Accessible Resources](actions/accessible-resources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jiraSoftwareCloud/actions/accessible-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a new comment in Jira Software Cloud. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Jira Software Cloud. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Jira Software Cloud. |
| [Get Comments](actions/get-comments.md) | read | Retrieves issue comments from Jira Software Cloud. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Jira Software Cloud. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Components Paginated](actions/get-project-components-paginated.md) | read | Retrieves project components from Jira Software Cloud. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Issue](actions/assign-issue.md) | update | Updates an issue assignee in Jira Software Cloud. |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Jira Software Cloud. |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Jira Software Cloud. |
| [Edit Issue](actions/edit-issue.md) | update | Updates an existing issue in Jira Software Cloud. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from Jira Software Cloud. |
| [Search Issues Using JQL Enhanced Search (GET)](actions/search-issues-using-jql-enhanced-search-get.md) | read | Finds issues in Jira Software Cloud using JQL. |
| [Search Issues Using JQL Enhanced Search (POST)](actions/search-issues-using-jql-enhanced-search-post.md) | read | Finds issues in Jira Software Cloud using JQL. |
| [Transition Issue](actions/transition-issue.md) | update | Transitions an issue in Jira Software Cloud. |

### Issue Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Issues Using JQL](actions/count-issues-using-jql.md) | read | Retrieves an approximate JQL issue count from Jira Software Cloud. |

### Issue Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Create Metadata Issue Types For Project](actions/get-create-metadata-issue-types-for-project.md) | read | Retrieves project issue types for Jira Software Cloud issue creation. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Jira Software Cloud. |
| [Get Projects Paginated](actions/get-projects-paginated.md) | read | Retrieves projects from Jira Software Cloud. |

### Project Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Statuses](actions/get-project-statuses.md) | read | Retrieves project statuses from Jira Software Cloud. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Accessible Resources](actions/accessible-resources.md) | read | Retrieves accessible Jira Software Cloud sites for this token. |

### Transition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transitions](actions/get-transitions.md) | read | Retrieves issue transitions from Jira Software Cloud. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current Jira Software Cloud user. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Jira Software Cloud. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Versions Paginated](actions/get-project-versions-paginated.md) | read | Retrieves project versions from Jira Software Cloud. |

