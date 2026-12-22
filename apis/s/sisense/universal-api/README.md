# <img src="https://images.mindcloud.co/apps/icons/idk-v1e1b-i-logos_1775591273347.png" alt="Sisense logo" width="28" height="28"> Sisense: Universal API

Manage Sisense dashboards, users, and analytics data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sisense/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sisense.com
- **Vendor API docs:** https://developer.sisense.com/guides/restApi/using-rest-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sisense/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (41)

### Build Task

| Action | Operation | Description |
| --- | --- | --- |
| [Build Extract Datamodel](actions/build-extract-datamodel.md) | create | Starts an extract datamodel build in Sisense. |
| [Cancel Build Task](actions/cancel-build-task.md) | delete | Cancels an existing Sisense build task. |
| [Cancel Build Tasks For Datamodel](actions/cancel-build-tasks-for-datamodel.md) | delete | Cancels build tasks for a Sisense datamodel. |
| [Get Build Task Status](actions/get-build-task-status.md) | read | Retrieves build task status from Sisense. |
| [List Build Tasks](actions/list-build-tasks.md) | read | Retrieves build tasks from a Sisense instance. |
| [Publish Live Datamodel](actions/publish-live-datamodel.md) | create | Publishes a live datamodel in Sisense. |

### Datamodel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blank Datamodel](actions/create-blank-datamodel.md) | create | Creates a blank datamodel in Sisense. |
| [Delete Datamodel](actions/delete-datamodel.md) | delete | Deletes an existing datamodel from Sisense. |
| [Get Datamodel](actions/get-datamodel.md) | read | Retrieves a datamodel from a Sisense instance. |
| [List Datamodels](actions/list-datamodels.md) | read | Retrieves datamodels from a Sisense instance. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dataset](actions/create-dataset.md) | create | Creates a dataset in a Sisense datamodel. |
| [Delete Dataset](actions/delete-dataset.md) | delete | Deletes an existing dataset from Sisense. |
| [Get Dataset](actions/get-dataset.md) | read | Retrieves a dataset from a Sisense datamodel. |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from a Sisense datamodel. |
| [Update Dataset Connection](actions/update-dataset-connection.md) | update | Updates a dataset connection in Sisense. |

### Live Security Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Live Security Rule By Id](actions/delete-live-security-rule-by-id.md) | delete | Deletes a live security rule from Sisense. |
| [Delete Live Security Rules For A Column](actions/delete-live-security-rules-for-a-column.md) | delete | Deletes live security rules for a Sisense column. |

### Relation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Relation](actions/create-relation.md) | create | Creates a relation in a Sisense datamodel. |
| [Delete Relation](actions/delete-relation.md) | delete | Deletes an existing relation from Sisense. |
| [Get Relation](actions/get-relation.md) | read | Retrieves a relation from a Sisense datamodel. |
| [List Relations](actions/list-relations.md) | read | Retrieves relations from a Sisense datamodel. |
| [Update Relation](actions/update-relation.md) | update | Updates an existing relation in Sisense. |

### Security Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Extract Security Rules In Bulk](actions/create-extract-security-rules-in-bulk.md) | create | Creates extract security rules in Sisense. |
| [Create Live Datamodel Security Rules](actions/create-live-datamodel-security-rules.md) | create | Creates live datamodel security rules in Sisense. |
| [Get Extract Datamodel Security Rules](actions/get-extract-datamodel-security-rules.md) | read | Retrieves extract datamodel security rules from Sisense. |
| [Get Extract Security Rules For Dimension](actions/get-extract-security-rules-for-dimension.md) | read | Retrieves extract security rules for a Sisense dimension. |
| [List Live Datamodel Security Rules](actions/list-live-datamodel-security-rules.md) | read | Retrieves live datamodel security rules from Sisense. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a table in a Sisense dataset. |
| [Delete Table](actions/delete-table.md) | delete | Deletes an existing table from Sisense. |
| [Get Table](actions/get-table.md) | read | Retrieves a table from a Sisense dataset. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from a Sisense dataset. |
| [Update Table](actions/update-table.md) | update | Updates an existing table in Sisense. |

### Table Column

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Column To Table](actions/add-custom-column-to-table.md) | update | Adds a custom column to a Sisense table. |
| [Delete Table Column](actions/delete-table-column.md) | delete | Deletes a column from a Sisense table. |
| [Hide Or Show Table Column](actions/hide-or-show-table-column.md) | update | Updates a Sisense table column visibility. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from a Sisense instance. |

### Viewpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Viewpoint](actions/create-viewpoint.md) | create | Creates a new viewpoint in Sisense. |
| [Delete Viewpoint](actions/delete-viewpoint.md) | delete | Deletes an existing viewpoint from Sisense. |
| [Get Viewpoint](actions/get-viewpoint.md) | read | Retrieves a viewpoint from a Sisense instance. |
| [List Viewpoints](actions/list-viewpoints.md) | read | Retrieves viewpoints from a Sisense instance. |
| [Update Viewpoint](actions/update-viewpoint.md) | update | Updates an existing viewpoint in Sisense. |

