# <img src="https://images.mindcloud.co/apps/icons/9c44412a-238d-4bdb-96bc-95edca4af4b7-5_1777051782498.png" alt="Infisical logo" width="28" height="28"> Infisical: Universal API

Manage secrets, certificates, and secure infrastructure access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/infisical/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://infisical.com
- **Vendor API docs:** https://infisical.com/docs/api-reference/overview/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Folder By ID](actions/get-folder-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infisical/actions/get-folder-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (21)

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in an Infisical project. |
| [Delete Environment](actions/delete-environment.md) | delete | Deletes an existing environment from an Infisical project. |
| [Update Environment](actions/update-environment.md) | update | Updates an existing environment in an Infisical project. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in an Infisical environment. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Infisical by ID or name. |
| [Get Folder By ID](actions/get-folder-by-id.md) | read | Retrieves a folder from Infisical by ID. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from a project environment in Infisical. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create | Authenticates with Infisical using Universal Auth. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Infisical. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Infisical. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Infisical by ID. |
| [Get Project By Slug](actions/get-project-by-slug.md) | read | Retrieves a project from Infisical by slug. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Infisical. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Infisical. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Secret](actions/create-secret.md) | create | Creates a new secret in a project environment in Infisical. |
| [Delete Secret](actions/delete-secret.md) | delete | Deletes an existing secret from a project environment in Infisical. |
| [List Secrets](actions/list-secrets.md) | read | Retrieves secrets from a project environment in Infisical. |
| [Retrieve Secret](actions/retrieve-secret.md) | read | Retrieves a secret from a project environment in Infisical. |
| [Update Secret](actions/update-secret.md) | update | Updates an existing secret in a project environment in Infisical. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag for a project in Infisical. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags for a project in Infisical. |

