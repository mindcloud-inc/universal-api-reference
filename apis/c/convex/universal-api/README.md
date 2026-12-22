# <img src="https://images.mindcloud.co/apps/icons/9a72d8f2-e4a4-406d-ad12-ec4dc08b3829-0_1776821307748.png" alt="Convex logo" width="28" height="28"> Convex: Universal API

Connect Convex's Management API to read team and project metadata using bearer-token authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/convex/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://convex.dev
- **Vendor API docs:** https://docs.convex.dev/management-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Token Details](actions/get-token-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convex/actions/get-token-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Deployments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deployment](actions/create-deployment.md) | create | Creates a new deployment in Convex. |
| [Delete Deployment](actions/delete-deployment.md) | delete | Deletes an existing deployment from Convex. |
| [Get Deployment](actions/get-deployment.md) | read | Retrieves a Convex deployment by name. |
| [Get Project Deployment](actions/get-project-deployment.md) | read | Retrieves a deployment from a Convex project. |
| [Get Project Deployment By Slug](actions/get-project-deployment-by-slug.md) | read | Retrieves a deployment from Convex by project slug. |
| [List Deployment Classes](actions/list-deployment-classes.md) | read | Retrieves deployment classes from a Convex team. |
| [List Deployment Regions](actions/list-deployment-regions.md) | read | Retrieves deployment regions from a Convex team. |
| [List Local Deployments](actions/list-local-deployments.md) | read | Retrieves local deployments from a Convex team. |
| [List Project Deployments](actions/list-project-deployments.md) | read | Retrieves deployments from a Convex project. |
| [List Team Deployments](actions/list-team-deployments.md) | read | Retrieves deployments from a Convex team. |
| [Update Deployment](actions/update-deployment.md) | update | Updates an existing deployment in Convex. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [List Default Environment Variables](actions/list-default-environment-variables.md) | read | Retrieves default environment variables from a Convex project. |
| [Update Default Environment Variables](actions/update-default-environment-variables.md) | update | Updates default environment variables in Convex. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Convex. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Convex. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Convex by ID. |
| [Get Project By Slug](actions/get-project-by-slug.md) | read | Retrieves a project from Convex by slug. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Convex team. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [List Preview Deploy Keys](actions/list-preview-deploy-keys.md) | read | Retrieves preview deploy keys from a Convex project. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Details](actions/get-token-details.md) | read | Retrieves details about the current Convex token. |

