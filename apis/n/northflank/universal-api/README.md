# <img src="https://images.mindcloud.co/apps/icons/northflank_1776198674161.png" alt="Northflank logo" width="28" height="28"> Northflank: Universal API

Northflank API integration for team-scoped project, service, job, addon, secret, volume, and domain management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/northflank/latest
- **Category:** IT Operations / DevOps
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://northflank.com
- **Vendor API docs:** https://northflank.com/docs/v1/api/use-the-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/northflank/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Addon

| Action | Operation | Description |
| --- | --- | --- |
| [Create addon](actions/create-addon.md) | create | Creates a new addon in Northflank. |
| [Get addon](actions/get-addon.md) | read | Retrieves an addon from Northflank by ID. |
| [List addons](actions/list-addons.md) | read | Retrieves addons for a Northflank project. |

### Addon Type

| Action | Operation | Description |
| --- | --- | --- |
| [List addon types](actions/list-addon-types.md) | read | Retrieves available addon types from Northflank. |

### Api Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get API status](actions/get-api-status.md) | read | Retrieves the current Northflank API status. |

### Backup Destination

| Action | Operation | Description |
| --- | --- | --- |
| [List backup destinations](actions/list-backup-destinations.md) | read | Retrieves backup destinations for your Northflank account. |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [Build service](actions/build-service.md) | create | Starts a new build for a Northflank service. |
| [Get service build](actions/get-service-build.md) | read | Retrieves a build for a Northflank service. |

### Cloud Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List cloud providers](actions/list-cloud-providers.md) | read | Retrieves available cloud providers from Northflank. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List domains](actions/list-domains.md) | read | Retrieves available domains from your Northflank account. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create job](actions/create-job.md) | create | Creates a new job in Northflank. |
| [Get job](actions/get-job.md) | read | Retrieves a job from Northflank by ID. |
| [Get job run](actions/get-job-run.md) | read | Retrieves a Northflank job run by ID. |
| [Job logs](actions/job-logs.md) | read | Retrieves logs for a Northflank job. |
| [List jobs](actions/list-jobs.md) | read | Retrieves jobs for a Northflank project. |
| [Trigger job run](actions/trigger-job-run.md) | create | Starts a new job run in Northflank. |
| [Update job](actions/update-job.md) | update | Updates an existing job in Northflank. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List plans](actions/list-plans.md) | read | Retrieves available plans for your Northflank account. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create project](actions/create-project.md) | create | Creates a new project in Northflank. |
| [Delete project](actions/delete-project.md) | delete | Deletes an existing project from Northflank. |
| [Get project](actions/get-project.md) | read | Retrieves a project from Northflank by ID. |
| [List projects](actions/list-projects.md) | read | Retrieves projects for the authenticated Northflank account. |
| [Update project](actions/update-project.md) | update | Updates an existing project in Northflank. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [List regions](actions/list-regions.md) | read | Retrieves available regions for your Northflank account. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [List secrets](actions/list-secrets.md) | read | Retrieves secrets for the authenticated Northflank account. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Get service](actions/get-service.md) | read | Retrieves a service from Northflank by ID. |
| [List services](actions/list-services.md) | read | Retrieves services for a Northflank project. |
| [Service logs](actions/service-logs.md) | read | Retrieves logs for a Northflank service. |
| [Service metrics](actions/service-metrics.md) | read | Retrieves metrics for a Northflank service. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List tags](actions/list-tags.md) | read | Retrieves resource tags from your Northflank account. |

