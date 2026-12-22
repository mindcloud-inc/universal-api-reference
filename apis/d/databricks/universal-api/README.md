# <img src="https://images.mindcloud.co/apps/icons/images-2_1773939622911.png" alt="Databricks logo" width="28" height="28"> Databricks: Universal API

Manage Databricks account and workspace resources through official Databricks REST APIs using OAuth 2.0 service-principal credentials.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/databricks/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.databricks.com/
- **Vendor API docs:** https://docs.databricks.com/api/workspace/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Cluster

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cluster](actions/create-cluster.md) | create | Creates a new cluster in the Databricks workspace. |
| [Delete Cluster](actions/delete-cluster.md) | delete | Deletes an existing cluster from the Databricks workspace. |
| [Get Cluster](actions/get-cluster.md) | read | Retrieves a cluster from the Databricks workspace. |
| [List Clusters](actions/list-clusters.md) | read | Retrieves clusters from the Databricks workspace. |
| [Restart Cluster](actions/restart-cluster.md) | update | Restarts an existing cluster in the Databricks workspace. |
| [Start Cluster](actions/start-cluster.md) | update | Starts an existing cluster in the Databricks workspace. |
| [Update Cluster](actions/update-cluster.md) | update | Updates an existing cluster in the Databricks workspace. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in the Databricks account. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from the Databricks account. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from the Databricks account. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in the Databricks account. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in the Databricks workspace. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from the Databricks workspace. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from the Databricks workspace. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in the Databricks workspace. |

### Job Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Run](actions/get-job-run.md) | read | Retrieves a job run from the Databricks workspace. |
| [Get Job Run Output](actions/get-job-run-output.md) | read | Retrieves output for a Databricks job run. |
| [List Job Runs](actions/list-job-runs.md) | read | Retrieves job runs from the Databricks workspace. |
| [Run Job Now](actions/run-job-now.md) | create | Runs a Databricks job immediately by job ID. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline](actions/create-pipeline.md) | create | Creates a new pipeline in the Databricks workspace. |
| [Get Pipeline](actions/get-pipeline.md) | read | Retrieves a pipeline from the Databricks workspace. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from the Databricks workspace. |

### Pipeline Update

| Action | Operation | Description |
| --- | --- | --- |
| [Start Pipeline Update](actions/start-pipeline-update.md) | create | Starts a pipeline update in Databricks. |

### Service Principal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Principal](actions/create-service-principal.md) | create | Creates a new service principal in the Databricks account. |
| [Get Service Principal](actions/get-service-principal.md) | read | Retrieves a service principal from the Databricks account. |
| [List Service Principals](actions/list-service-principals.md) | read | Retrieves service principals from the Databricks account. |
| [Update Service Principal](actions/update-service-principal.md) | update | Updates an existing service principal in the Databricks account. |

### Sql Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Get SQL Warehouse](actions/get-sql-warehouse.md) | read | Retrieves a SQL warehouse from the Databricks workspace. |
| [List SQL Warehouses](actions/list-sql-warehouses.md) | read | Retrieves SQL warehouses from the Databricks workspace. |
| [Start SQL Warehouse](actions/start-sql-warehouse.md) | update | Starts a SQL warehouse in the Databricks workspace. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in the Databricks account. |
| [Get User](actions/get-user.md) | read | Retrieves a user from the Databricks account. |
| [List Users](actions/list-users.md) | read | Retrieves users from the Databricks account. |
| [Update User](actions/update-user.md) | update | Updates an existing user in the Databricks account. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from the Databricks account. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from the Databricks account. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in the Databricks account. |

### Workspace Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Workspace Assignment](actions/delete-workspace-assignment.md) | delete | Deletes a workspace assignment from Databricks. |
| [List Workspace Assignments](actions/list-workspace-assignments.md) | read | Retrieves workspace assignments from Databricks for a workspace. |
| [Update Workspace Assignment](actions/update-workspace-assignment.md) | create | Updates a workspace assignment in Databricks. |

