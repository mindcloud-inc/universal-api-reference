# <img src="https://images.mindcloud.co/apps/icons/mendix_1776800649637.png" alt="Mendix logo" width="28" height="28"> Mendix: Universal API

Mendix is a low-code application development and deployment platform. This connector wraps Mendix Platform APIs for managing projects, apps, repository metadata, epics, feedback, catalog assets, webhooks, categories, and related operational resources through PAT-authenticated API calls.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mendix/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mendix.com/
- **Vendor API docs:** https://docs.mendix.com/apidocs-mxsdk/apidocs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendix/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (14)

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Creation Job](actions/get-project-creation-job.md) | read | Retrieves a project creation job status from Mendix. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Mendix and returns a job. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Mendix. |
| [Get Project](actions/get-project.md) | read | Retrieves full project details from Mendix. |
| [List Account Projects](actions/list-account-projects.md) | read | Retrieves company-owned projects for an account in Mendix. |
| [List Projects](actions/list-projects.md) | read | Retrieves company-owned projects from Mendix. |
| [List User Projects](actions/list-user-projects.md) | read | Retrieves a user's project memberships from Mendix. |
| [Update Project Categories](actions/update-project-categories.md) | update | Updates project category assignments in Mendix. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Role](actions/get-project-role.md) | read | Retrieves a project role from Mendix. |
| [List Account Project Roles](actions/list-account-project-roles.md) | read | Retrieves project roles for an account in Mendix. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Member](actions/add-project-member.md) | create | Adds a project team member in Mendix or sends an invitation. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project team members from Mendix. |
| [Remove Project Member](actions/remove-project-member.md) | delete | Removes a project team member from Mendix. |
| [Update Project Member](actions/update-project-member.md) | update | Updates a project team member in Mendix. |

