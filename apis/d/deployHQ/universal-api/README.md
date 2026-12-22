# <img src="https://images.mindcloud.co/apps/icons/deploy-hq_1776273913753.png" alt="DeployHQ logo" width="28" height="28"> DeployHQ: Universal API

DeployHQ automates deployments from Git repositories to servers, with API access for managing projects, deployments, servers, repositories, templates, and deployment configuration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deployHQ/latest
- **Category:** IT Operations / DevOps
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deployhq.com
- **Vendor API docs:** https://www.deployhq.com/support/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deployHQ/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [List Repository Branches](actions/list-repository-branches.md) | read | Retrieves repository branches from DeployHQ. |

### Commit

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Commits](actions/list-recent-commits.md) | read | Retrieves recent repository commits from DeployHQ. |

### Deployment

| Action | Operation | Description |
| --- | --- | --- |
| [Abort Deployment](actions/abort-deployment.md) | update | Aborts a running deployment in DeployHQ. |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a deployment from DeployHQ. |
| [List Deployments](actions/list-deployments.md) | read | Retrieves deployments for a project from DeployHQ. |
| [Queue Deployment](actions/queue-deployment.md) | create | Creates a deployment for a project in DeployHQ. |
| [Retry Deployment](actions/retry-deployment.md) | update | Retries an existing deployment in DeployHQ. |
| [Rollback Deployment](actions/rollback-deployment.md) | update | Rolls back a deployment in DeployHQ. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read | Retrieves project integrations from DeployHQ. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in DeployHQ. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from DeployHQ. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from DeployHQ. |
| [List Projects](actions/list-projects.md) | read | Retrieves all projects from DeployHQ. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in DeployHQ. |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Replace Repository](actions/create-or-replace-repository.md) | update | Creates or replaces the repository in DeployHQ. |
| [Get Repository](actions/get-repository.md) | read | Retrieves the repository for a project from DeployHQ. |
| [Update Repository](actions/update-repository.md) | update | Updates the repository for a project in DeployHQ. |

### Revision

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Revision](actions/get-latest-revision.md) | read | Retrieves the latest repository revision from DeployHQ. |

### Server

| Action | Operation | Description |
| --- | --- | --- |
| [Create Server](actions/create-server.md) | create | Creates a new server in DeployHQ. |
| [Delete Server](actions/delete-server.md) | delete | Deletes an existing server from DeployHQ. |
| [Get Server](actions/get-server.md) | read | Retrieves a server from DeployHQ. |
| [List Servers](actions/list-servers.md) | read | Retrieves all servers for a project from DeployHQ. |
| [Update Server](actions/update-server.md) | update | Updates an existing server in DeployHQ. |

### Test Access

| Action | Operation | Description |
| --- | --- | --- |
| [Run Server Test Access](actions/run-server-test-access.md) | create | Runs a server access test in DeployHQ. |

