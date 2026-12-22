# <img src="https://images.mindcloud.co/apps/icons/dremio-icon_1775836514498.png" alt="Dremio logo" width="28" height="28"> Dremio: Universal API

Dremio Cloud API for projects, catalog objects, SQL jobs, scripts, reflections, search, and source administration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dremio/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 63
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dremio.com/
- **Vendor API docs:** https://docs.dremio.com/dremio-cloud/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Catalog](actions/list-catalog.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dremio/actions/list-catalog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

## Actions (63)

### Catalog Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalog](actions/list-catalog.md) | read | Retrieves catalog entries from a Dremio project. |

### Catalog Grants

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Grants](actions/get-catalog-grants.md) | read | Retrieves grants for a catalog entry in Dremio. |
| [Update Catalog Grants](actions/update-catalog-grants.md) | update | Updates grants for a catalog entry in Dremio. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset](actions/get-dataset.md) | read |  |

### Engine

| Action | Operation | Description |
| --- | --- | --- |
| [Create Engine](actions/create-engine.md) | create | Creates a new engine in a Dremio project. |
| [Delete Engine](actions/delete-engine.md) | delete | Deletes an existing engine from a Dremio project. |
| [Disable Engine](actions/disable-engine.md) | update | Disables an engine in a Dremio project. |
| [Enable Engine](actions/enable-engine.md) | update | Enables an engine in a Dremio project. |
| [Get Engine](actions/get-engine.md) | read | Retrieves an engine from a Dremio project. |
| [List Engines](actions/list-engines.md) | read | Retrieves engines from a Dremio project. |
| [Update Engine](actions/update-engine.md) | update | Updates an existing engine in a Dremio project. |

### Engine Rules

| Action | Operation | Description |
| --- | --- | --- |
| [List Engine Rules](actions/list-engine-rules.md) | read | Retrieves engine rules from a Dremio project. |

### External Token Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Create External Token Provider](actions/create-external-token-provider.md) | create | Creates a new external token provider in Dremio. |
| [Delete External Token Provider](actions/delete-external-token-provider.md) | delete | Deletes an external token provider from Dremio. |
| [Disable External Token Provider](actions/disable-external-token-provider.md) | update | Disables an external token provider in Dremio. |
| [Enable External Token Provider](actions/enable-external-token-provider.md) | update | Enables an external token provider in Dremio. |
| [Get External Token Provider](actions/get-external-token-provider.md) | read | Retrieves an external token provider from Dremio by ID. |
| [List External Token Providers](actions/list-external-token-providers.md) | read | Retrieves external token providers from Dremio. |
| [Update External Token Provider](actions/update-external-token-provider.md) | update | Updates an external token provider in Dremio. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from a Dremio project. |

### Identity Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Create Identity Provider](actions/create-identity-provider.md) | create | Creates a new identity provider in Dremio. |
| [Delete Identity Provider](actions/delete-identity-provider.md) | delete | Deletes an identity provider from Dremio. |
| [Disable Identity Provider](actions/disable-identity-provider.md) | update | Disables an identity provider in Dremio. |
| [Enable Identity Provider](actions/enable-identity-provider.md) | update | Enables an identity provider in Dremio. |
| [Get Identity Provider](actions/get-identity-provider.md) | read | Retrieves an identity provider from Dremio by ID. |
| [List Identity Providers](actions/list-identity-providers.md) | read | Retrieves identity providers from Dremio. |
| [Update Identity Provider](actions/update-identity-provider.md) | update | Updates an identity provider in Dremio. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Job](actions/cancel-job.md) | update | Cancels a job in a Dremio project. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from a Dremio project. |

### Job Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Results](actions/get-job-results.md) | read | Retrieves results for a Dremio job. |

### Maintenance Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Maintenance Task](actions/create-maintenance-task.md) | create | Creates a new maintenance task in a Dremio project. |
| [Delete Maintenance Task](actions/delete-maintenance-task.md) | delete | Deletes an existing maintenance task from a Dremio project. |
| [Get Maintenance Task](actions/get-maintenance-task.md) | read | Retrieves a maintenance task from a Dremio project. |
| [List Maintenance Tasks](actions/list-maintenance-tasks.md) | read | Retrieves maintenance tasks from a Dremio project. |
| [Update Maintenance Task](actions/update-maintenance-task.md) | update | Updates an existing maintenance task in a Dremio project. |

### Personal Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Personal Access Token](actions/create-personal-access-token.md) | create | Creates a new personal access token in Dremio. |
| [Delete Personal Access Token](actions/delete-personal-access-token.md) | delete | Deletes personal access tokens for a Dremio user. |
| [Delete Personal Access Token By ID](actions/delete-personal-access-token-by-id.md) | delete | Deletes a personal access token from Dremio by ID. |
| [Get Personal Access Tokens](actions/get-personal-access-tokens.md) | read | Retrieves personal access tokens for a Dremio user. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Dremio. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Dremio. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Dremio by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Dremio. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Dremio. |

### Reflection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reflection](actions/create-reflection.md) | create | Creates a new reflection in a Dremio project. |
| [Delete Reflection](actions/delete-reflection.md) | delete | Deletes an existing reflection from a Dremio project. |
| [Get Reflection Summary](actions/get-reflection-summary.md) | read | Retrieves a reflection summary from Dremio. |
| [List Dataset Reflections](actions/list-dataset-reflections.md) | read | Retrieves reflections for a dataset in Dremio. |
| [List Reflections](actions/list-reflections.md) | read | Retrieves reflections from a Dremio project. |
| [Update Reflection](actions/update-reflection.md) | update | Updates an existing reflection in a Dremio project. |

### Reflection Refresh

| Action | Operation | Description |
| --- | --- | --- |
| [Refresh Reflection](actions/refresh-reflection.md) | update | Refreshes an existing reflection in a Dremio project. |

### Script

| Action | Operation | Description |
| --- | --- | --- |
| [Create Script](actions/create-script.md) | create | Creates a new script in a Dremio project. |
| [Delete Script](actions/delete-script.md) | delete | Deletes an existing script from a Dremio project. |
| [Get Script](actions/get-script.md) | read | Retrieves a script from a Dremio project. |
| [List Scripts](actions/list-scripts.md) | read | Retrieves scripts from a Dremio project. |
| [Update Script](actions/update-script.md) | update | Updates an existing script in a Dremio project. |

### Script Batch Delete

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Delete Scripts](actions/batch-delete-scripts.md) | delete | Deletes scripts from a Dremio project in batch. |

### Script Grants

| Action | Operation | Description |
| --- | --- | --- |
| [Get Script Grants](actions/get-script-grants.md) | read | Retrieves grants for a script in Dremio. |
| [Update Script Grants](actions/update-script-grants.md) | update | Updates grants for a script in Dremio. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Searches a Dremio project for matching resources. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Source](actions/get-source.md) | read | Retrieves a source from a Dremio project. |

### Source Permission Cache

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Source Permission Cache](actions/clear-source-permission-cache.md) | delete | Clears a source permission cache in Dremio. |

### Sql Job

| Action | Operation | Description |
| --- | --- | --- |
| [Submit SQL Query](actions/submit-sql-query.md) | create | Creates a SQL job in a Dremio project. |

