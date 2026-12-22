# <img src="https://images.mindcloud.co/apps/icons/69a7462bd62d564f235e64b2-favicon_1777051862042.png" alt="Porter logo" width="28" height="28"> Porter: Universal API

Manage Porter projects, applications, clusters, and deployments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/porter/latest
- **Category:** IT Operations / DevOps
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.porter.run
- **Vendor API docs:** https://docs.porter.run/standard/cli/command-reference/porter-project

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/porter/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Applications](actions/list-applications.md) | read | Retrieves applications from a Porter project. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Logs](actions/list-audit-logs.md) | read | Retrieves audit logs from a Porter project. |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [List Build Settings](actions/list-build-settings.md) | read | Retrieves build settings from a Porter project. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [List Environment Groups](actions/list-environment-groups.md) | read | Retrieves environment groups from a Porter project. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Invites](actions/list-project-invites.md) | read | Retrieves invites from a Porter project. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Job Runs](actions/list-job-runs.md) | read | Retrieves job runs from a Porter project. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Cloud Accounts](actions/list-cloud-accounts.md) | read | Retrieves cloud accounts from a Porter project. |
| [List Clusters](actions/list-clusters.md) | read | Retrieves clusters from a Porter project. |
| [List Migrations](actions/list-migrations.md) | read | Retrieves migrations from a Porter project. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves project details from Porter. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Porter. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Services](actions/list-services.md) | read | Retrieves services from a Porter project. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Porter. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves members from a Porter project. |

