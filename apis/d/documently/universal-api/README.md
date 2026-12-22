# <img src="https://images.mindcloud.co/apps/icons/documently-icon_1775485918609.png" alt="Documently logo" width="28" height="28"> Documently: Universal API

Documently is a documentation management platform for versioning, branching, publishing, file storage, team collaboration, API tokens, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documently/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://documently.io
- **Vendor API docs:** https://app.documently.io/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documently/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [List API Tokens](actions/list-api-tokens.md) | read | Retrieves API tokens from Documently. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from Documently. |

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Branch](actions/create-branch.md) | create | Creates a new branch in Documently. |
| [Delete Branch](actions/delete-branch.md) | delete | Deletes an existing branch from Documently. |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from Documently. |
| [Retrieve Branch](actions/retrieve-branch.md) | read | Retrieves a branch from Documently. |
| [Update Branch](actions/update-branch.md) | update | Updates an existing branch in Documently. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invitation](actions/create-invitation.md) | create | Creates a new invitation in Documently. |
| [List Invitations](actions/list-invitations.md) | read | Retrieves invitations from Documently. |
| [Retrieve Invitation](actions/retrieve-invitation.md) | read | Retrieves an invitation from Documently. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Documently. |
| [Retrieve Organization](actions/retrieve-organization.md) | read | Retrieves an organization from Documently. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Permissions](actions/list-permissions.md) | read | Retrieves permissions from Documently. |
| [Retrieve Permission](actions/retrieve-permission.md) | read | Retrieves a permission from Documently. |
| [Update Permission](actions/update-permission.md) | update | Updates an existing permission in Documently. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Documently. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a project from Documently. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Documently. |

### Storage Directory

| Action | Operation | Description |
| --- | --- | --- |
| [List Storage Directories](actions/list-storage-directories.md) | read | Retrieves storage directories from Documently. |
| [Retrieve Storage Directory](actions/retrieve-storage-directory.md) | read | Retrieves a storage directory from Documently. |
| [Update Storage Directory](actions/update-storage-directory.md) | update | Updates an existing storage directory in Documently. |

### Storage File

| Action | Operation | Description |
| --- | --- | --- |
| [List Storage Files](actions/list-storage-files.md) | read | Retrieves storage files from Documently. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Current User](actions/retrieve-current-user.md) | read | Retrieves the current user from Documently. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from Documently. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Documently. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Documently. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Documently. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Documently. |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read | Retrieves a webhook from Documently. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Documently. |

### Webhook Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Logs](actions/list-webhook-logs.md) | read | Retrieves webhook logs from Documently. |

