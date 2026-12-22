# <img src="https://images.mindcloud.co/apps/icons/e3236af1-c400-48ae-87d8-8a6cc2fafb1a-2_1776092847800.png" alt="Scaleway logo" width="28" height="28"> Scaleway: Universal API

Scaleway is a cloud infrastructure platform for managing projects and other cloud resources through the Scaleway API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scaleway/latest
- **Category:** IT Operations / DevOps
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scaleway.com/
- **Vendor API docs:** https://www.scaleway.com/en/developers/api/account/project-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scaleway/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  }
}'
```

## Actions (20)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application](actions/create-application.md) | create | Creates a new application in Scaleway. |
| [Delete Application](actions/delete-application.md) | delete | Deletes an existing application from Scaleway. |
| [Get Application](actions/get-application.md) | read | Retrieves an application from Scaleway. |
| [List Applications](actions/list-applications.md) | read | Retrieves applications from Scaleway for an organization. |
| [Update Application](actions/update-application.md) | update | Updates an existing application in Scaleway. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Scaleway. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Scaleway. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Scaleway. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Scaleway for an organization. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Scaleway. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Scaleway. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Scaleway. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Scaleway. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Scaleway for an organization. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Scaleway. |

### Ssh Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create SSH Key](actions/create-ssh-key.md) | create | Creates a new SSH key in Scaleway. |
| [Delete SSH Key](actions/delete-ssh-key.md) | delete | Deletes an existing SSH key from Scaleway. |
| [Get SSH Key](actions/get-ssh-key.md) | read | Retrieves an SSH key from Scaleway. |
| [List SSH Keys](actions/list-ssh-keys.md) | read | Retrieves SSH keys from Scaleway for a project. |
| [Update SSH Key](actions/update-ssh-key.md) | update | Updates an existing SSH key in Scaleway. |

