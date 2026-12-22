# <img src="https://images.mindcloud.co/apps/icons/resco-cloud_1777486873221.png" alt="Resco Cloud logo" width="28" height="28"> Resco Cloud: Universal API

Access Resco Cloud REST and OData APIs to read metadata, query records, manage generic entity records, run server-side operations, and retrieve questionnaire data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rescoCloud/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.resco.net/
- **Vendor API docs:** https://docs.resco.net/wiki/Resco_CRM_Connector

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Who Am I](actions/who-am-i.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/who-am-i/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get OData Metadata](actions/get-o-data-metadata.md) | read | Retrieves OData metadata from Resco Cloud. |
| [List OData Entity Sets](actions/list-o-data-entity-sets.md) | read | Retrieves OData entity sets from Resco Cloud. |

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Export Organization Data](actions/export-organization-data.md) | read | Exports organization data and metadata from Resco Cloud. |
| [Export Project](actions/export-project.md) | read | Exports an app project definition from Resco Cloud. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Questionnaire Results](actions/list-questionnaire-results.md) | read | Retrieves questionnaire results from Resco Cloud. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Questionnaire Metadata](actions/get-questionnaire-metadata.md) | read | Retrieves questionnaire OData metadata from Resco Cloud. |
| [List Questionnaire Templates](actions/list-questionnaire-templates.md) | read | Retrieves questionnaire templates from Resco Cloud. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Report](actions/generate-report.md) | create | Generates a mobile report in Resco Cloud. |

### Request For Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Multiple Requests](actions/execute-multiple-requests.md) | create | Executes multiple data operations in Resco Cloud. |
| [Execute Request](actions/execute-request.md) | create | Executes a data operation in Resco Cloud. |

### Sync States

| Action | Operation | Description |
| --- | --- | --- |
| [Get Max Row Version](actions/get-max-row-version.md) | read | Retrieves the maximum database row version from Resco Cloud. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multiple Records](actions/create-multiple-records.md) | create | Creates multiple records in Resco Cloud. |
| [Create Record](actions/create-record.md) | create | Creates a record in Resco Cloud. |
| [Delete Multiple Records](actions/delete-multiple-records.md) | delete | Deletes multiple records from Resco Cloud. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from Resco Cloud. |
| [Fetch Records](actions/fetch-records.md) | read | Retrieves records from Resco Cloud using a Fetch query. |
| [Get Record Count](actions/get-record-count.md) | read | Retrieves entity record counts from Resco Cloud. |
| [List OData Entity Records](actions/list-o-data-entity-records.md) | read | Retrieves OData entity records from Resco Cloud. |
| [Select Records](actions/select-records.md) | read | Retrieves entity records from Resco Cloud. |
| [Update Multiple Records](actions/update-multiple-records.md) | update | Updates multiple records in Resco Cloud. |
| [Update Record](actions/update-record.md) | update | Updates a record in Resco Cloud. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Who Am I](actions/who-am-i.md) | read | Retrieves the current organization and user IDs from Resco Cloud. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create OData Webhook](actions/create-o-data-webhook.md) | create | Creates an OData webhook in Resco Cloud. |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Workflow](actions/execute-workflow.md) | create | Starts a workflow in Resco Cloud. |

