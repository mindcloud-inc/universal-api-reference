# <img src="https://images.mindcloud.co/apps/icons/51827949_1776944418213.png" alt="Deepset logo" width="28" height="28"> Deepset: Universal API

Build production-grade retrieval, search, pipeline, workspace, job, feedback, and administration automations for deepset Haystack Enterprise Platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deepset/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deepset.ai/
- **Vendor API docs:** https://docs.cloud.deepset.ai/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Read Current User](actions/read-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepset/actions/read-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline Logs](actions/get-pipeline-logs.md) | read | Retrieves logs for a Deepset pipeline. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Index By Name](actions/get-index-by-name.md) | read | Retrieves a Deepset index by name. |
| [List Indexes](actions/list-indexes.md) | read | Retrieves indexes from a Deepset workspace. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Query Set](actions/get-query-set.md) | read | Retrieves a query set from a Deepset workspace. |
| [Get Query Sets](actions/get-query-sets.md) | read | Retrieves query sets from a Deepset workspace. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from a Deepset workspace. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from a Deepset index. |
| [Get Pipeline Visualization](actions/get-pipeline-visualization.md) | read | Retrieves visualization data for a Deepset pipeline. |
| [Get Pipeline YAML Configs](actions/get-pipeline-yaml-configs.md) | read | Retrieves YAML configuration for a Deepset pipeline. |
| [Query Documents](actions/query-documents.md) | read | Queries documents in a Deepset index. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file from a Deepset workspace. |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves metadata for a file in Deepset. |
| [List Files](actions/list-files.md) | read | Retrieves files from a Deepset workspace. |
| [Query Files](actions/query-files.md) | read | Queries files in a Deepset workspace with SQL. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline Issues](actions/get-pipeline-issues.md) | read | Retrieves issues for a Deepset pipeline. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job from a Deepset workspace. |
| [Get Jobs](actions/get-jobs.md) | read | Retrieves jobs from a Deepset workspace. |
| [Get Shared Job](actions/get-shared-job.md) | read | Retrieves a shared job from a Deepset workspace. |
| [Get Shared Jobs](actions/get-shared-jobs.md) | read | Retrieves shared jobs from a Deepset workspace. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Chat](actions/chat.md) | read | Chats with a Deepset pipeline using one or more queries. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Count Documents](actions/count-documents.md) | read | Retrieves the document count for a Deepset index. |
| [Get Pipeline Stats](actions/get-pipeline-stats.md) | read | Retrieves statistics for a Deepset pipeline. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves your current Deepset organization details. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Permissions](actions/get-permissions.md) | read | Retrieves permissions for your Deepset organization. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a Deepset pipeline by name. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from a Deepset workspace. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Search Pipeline](actions/search-pipeline.md) | read | Searches a Deepset pipeline with one or more queries. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roles](actions/get-roles.md) | read | Retrieves roles for a Deepset organization. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Sessions](actions/get-search-sessions.md) | read | Retrieves search sessions from a Deepset workspace. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Health](actions/health.md) | read | Checks the health of the Deepset service. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a Deepset user by ID. |
| [Get Users](actions/get-users.md) | read | Retrieves users from your Deepset organization. |
| [Read Current User](actions/read-current-user.md) | read | Retrieves the current user from Deepset. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace By Name](actions/get-workspace-by-name.md) | read | Retrieves a Deepset workspace by name. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from your Deepset organization. |

