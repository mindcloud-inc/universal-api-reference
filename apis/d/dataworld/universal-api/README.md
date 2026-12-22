# <img src="https://images.mindcloud.co/apps/icons/dataworld_1776449347416.png" alt="data.world logo" width="28" height="28"> data.world: Universal API

data.world through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataworld/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://data.world
- **Vendor API docs:** https://developer.data.world/docs/data-world-for-developers/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Describe a SQL Query](actions/describe-sql-query.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/describe-sql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Dataset](actions/create-dataset.md) | create | Creates a dataset in data.world. |
| [Delete a Dataset](actions/delete-dataset.md) | delete | Deletes a dataset from data.world. |
| [Download a Dataset](actions/download-dataset.md) | read | Downloads a dataset from data.world. |
| [List Datasets for Owner](actions/list-datasets-for-owner.md) | read | Retrieves datasets for an owner from data.world. |
| [Create / Replace a Dataset](actions/replace-dataset.md) | update | Creates or replaces a dataset in data.world. |
| [Retrieve Dataset](actions/retrieve-dataset.md) | read | Retrieves a dataset from data.world. |
| [Retrieve a Dataset Version](actions/retrieve-dataset-version.md) | read | Retrieves a dataset version from data.world. |
| [Sync Files](actions/sync-files.md) | update | Synchronizes dataset files in data.world. |
| [Sync Files (via GET)](actions/sync-files-via-get.md) | read | Synchronizes dataset files in data.world using GET. |
| [Update a Dataset](actions/update-dataset.md) | update | Updates a dataset in data.world. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Add Files from URLs](actions/add-files-from-urls.md) | create | Adds files from URLs to a dataset in data.world. |
| [Delete Files](actions/delete-files.md) | delete | Deletes files from a dataset in data.world. |
| [Download a File](actions/download-file.md) | read | Downloads a file from data.world. |
| [Get File Description and Labels](actions/get-file-metadata.md) | read | Retrieves file descriptions and labels from data.world. |
| [Update File Description and Labels](actions/update-file-metadata.md) | update | Updates file descriptions and labels in data.world. |
| [Upload a File](actions/upload-file.md) | create | Uploads a file to data.world. |
| [Upload Files](actions/upload-files.md) | create | Uploads files to data.world. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Data Project](actions/create-project.md) | create | Creates a data project in data.world. |
| [Delete a Data Project](actions/delete-project.md) | delete | Deletes a data project from data.world. |
| [Link Dataset](actions/link-dataset.md) | update | Links a dataset to a project in data.world. |
| [List Projects for Owner](actions/list-projects-for-owner.md) | read | Retrieves projects for an owner from data.world. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a data project from data.world. |
| [Retrieve a Data Project Version](actions/retrieve-project-version.md) | read | Retrieves a data project version from data.world. |
| [Unlink Dataset](actions/unlink-dataset.md) | delete | Unlinks a dataset from a project in data.world. |
| [Update a Data Project](actions/update-project.md) | update | Updates a data project in data.world. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Describe a SQL Query](actions/describe-sql-query.md) | read | Describes a SQL query in data.world. |
| [Execute a Saved Query](actions/execute-saved-query.md) | read | Executes a saved query in data.world. |
| [Execute a Saved Query (with Parameters)](actions/execute-saved-query-with-parameters.md) | read | Executes a saved query with parameters in data.world. |
| [List User Saved Queries](actions/list-user-saved-queries.md) | read | Retrieves user saved queries from data.world. |
| [SQL Query](actions/sql-query.md) | read | Runs a SQL query in data.world. |

