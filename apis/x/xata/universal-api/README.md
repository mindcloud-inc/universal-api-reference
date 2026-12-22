# <img src="https://images.mindcloud.co/apps/icons/favicon-xata-io-48x48_1777484152800.png" alt="Xata logo" width="28" height="28"> Xata: Universal API

Xata is a PostgreSQL platform for instant database branching, projects, branches, credentials, metrics, GitHub mappings, and API key management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/xata/latest
- **Category:** IT Operations / Database
- **Actions:** 45
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://xata.io
- **Vendor API docs:** https://xata.io/docs/api-reference/organizations/get-list-of-organizations

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get list of organizations](actions/get-organizations-list.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-organizations-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (45)

### Apikey

| Action | Operation | Description |
| --- | --- | --- |
| [Create an Organization API Key](actions/create-organization-api-key.md) | create |  |
| [Create a User API Key](actions/create-user-api-key.md) | create |  |
| [Bulk delete API Keys for an organization](actions/delete-organization-api-keys.md) | delete |  |
| [Bulk delete API Keys for the authenticated user](actions/delete-user-api-keys.md) | delete |  |
| [List API Keys for an organization](actions/list-organization-api-keys.md) | read |  |
| [List API Keys for the authenticated user](actions/list-user-api-keys.md) | read |  |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create GitHub App installation](actions/create-github-app-installation.md) | create |  |
| [Create GitHub repository mapping](actions/create-github-repository.md) | create |  |
| [Delete GitHub repository mapping](actions/delete-github-repository.md) | delete |  |
| [Get GitHub repository for branch](actions/get-github-repository.md) | read |  |
| [List GitHub App installations for organization](actions/list-github-app-installations.md) | read |  |
| [Update GitHub App installation](actions/update-github-app-installation.md) | update |  |
| [Update GitHub repository mapping](actions/update-github-repository.md) | update |  |

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve branch logs](actions/branch-logs.md) | create |  |
| [Retrieve branch metrics](actions/branch-metrics.md) | create |  |
| [Create a new branch](actions/create-branch.md) | create |  |
| [Delete a branch](actions/delete-branch.md) | delete |  |
| [Get branch details](actions/describe-branch.md) | read |  |
| [Retrieve branch credentials](actions/get-branch-credentials.md) | read |  |
| [Get PostgreSQL configuration details](actions/get-branch-postgres-config.md) | read |  |
| [List all branches](actions/list-branches.md) | read |  |
| [Rotate branch credentials](actions/rotate-branch-credentials.md) | create |  |
| [Update branch details](actions/update-branch.md) | update |  |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Send an invitation to join an organization](actions/create-organization-invitation.md) | create |  |
| [Delete an invitation](actions/delete-organization-invitation.md) | delete |  |
| [Get details of a specific invitation](actions/get-organization-invitation.md) | read |  |
| [List invitations for an organization](actions/list-organization-invitations.md) | read |  |
| [Resend an invitation](actions/resend-organization-invitation.md) | create |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get organization details](actions/get-organization.md) | read |  |
| [Get list of organizations](actions/get-organizations-list.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new project](actions/create-project.md) | create |  |
| [Delete a project](actions/delete-project.md) | delete |  |
| [Get project backup by ID](actions/get-backup.md) | read |  |
| [Get project resource limits](actions/get-default-project-limits.md) | read |  |
| [Get project details](actions/get-project.md) | read |  |
| [List project backups](actions/list-backups.md) | read |  |
| [Get available extensions for image](actions/list-extensions.md) | read |  |
| [Get available images](actions/list-images.md) | read |  |
| [Get available instance types](actions/list-instance-types.md) | read |  |
| [List all projects](actions/list-projects.md) | read |  |
| [Get available regions](actions/list-regions.md) | read |  |
| [Create a new branch from a backup of another branch](actions/restore-from-backup.md) | create |  |
| [Update project details](actions/update-project.md) | update |  |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Execute SQL query](actions/query.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List members of an organization](actions/list-organization-members.md) | read |  |

