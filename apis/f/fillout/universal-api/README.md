# <img src="https://images.mindcloud.co/apps/icons/fillout-icon_1776260648290.png" alt="Fillout logo" width="28" height="28"> Fillout: Universal API

Connect Fillout forms and Zite databases to list forms, manage submissions, and work with databases, tables, fields, and records through the Fillout REST APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fillout/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fillout.com/
- **Vendor API docs:** https://support.fillout.com/help/database/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fillout/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new field in Fillout. |
| [Delete Field](actions/delete-field.md) | delete | Deletes a field from Fillout. |
| [Update Field](actions/update-field.md) | update | Updates a field in Fillout. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a new database in Fillout. |
| [Delete Database](actions/delete-database.md) | delete | Deletes a database from Fillout. |
| [Get Database By Id](actions/get-database-by-id.md) | read | Retrieves a database from Fillout by ID. |
| [Get Databases](actions/get-databases.md) | read | Retrieves databases from Fillout. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Metadata](actions/get-form-metadata.md) | read | Retrieves form metadata from Fillout. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Fillout. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Submission](actions/create-form-submission.md) | create | Creates form submissions in Fillout. |
| [Create Record](actions/create-record.md) | create | Creates a new record in Fillout. |
| [Create Table](actions/create-table.md) | create | Creates a new table in Fillout. |
| [Delete Form Submission](actions/delete-form-submission.md) | delete | Deletes a form submission from Fillout. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from Fillout. |
| [Delete Table](actions/delete-table.md) | delete | Deletes a table from Fillout. |
| [Get Form Submission](actions/get-form-submission.md) | read | Retrieves a form submission from Fillout. |
| [Get Record By Id](actions/get-record-by-id.md) | read | Retrieves a record from Fillout by ID. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves form submissions from Fillout. |
| [List Records](actions/list-records.md) | read | Retrieves records from Fillout. |
| [Update Record](actions/update-record.md) | update | Updates a record in Fillout. |
| [Update Table](actions/update-table.md) | update | Updates a table in Fillout. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database Webhook](actions/create-database-webhook.md) | create | Creates a database webhook in Fillout. |
| [Create Form Webhook](actions/create-form-webhook.md) | create | Creates a form webhook in Fillout. |
| [Delete Database Webhook](actions/delete-database-webhook.md) | delete | Deletes a database webhook from Fillout. |
| [Delete Form Webhook](actions/delete-form-webhook.md) | delete | Deletes a form webhook from Fillout. |
| [List Database Webhooks](actions/list-database-webhooks.md) | read | Retrieves database webhooks from Fillout. |

