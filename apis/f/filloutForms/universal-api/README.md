# <img src="https://images.mindcloud.co/apps/icons/fillout-forms_1772806492562.png" alt="Fillout Forms logo" width="28" height="28"> Fillout Forms: Universal API

Build forms, collect responses, automate workflows, and analyze results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/filloutForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fillout.com
- **Vendor API docs:** https://www.fillout.com/help/fillout-rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a database in Fillout. |
| [Delete Database](actions/delete-database.md) | delete | Deletes a database from Fillout. |
| [Get Database by ID](actions/get-database-by-id.md) | read | Retrieves a database by ID from Fillout. |
| [List Databases](actions/list-databases.md) | read | Retrieves databases from Fillout. |

### Database Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database Webhook](actions/create-database-webhook.md) | create | Creates a database webhook in Fillout. |
| [Delete Database Webhook](actions/delete-database-webhook.md) | delete | Deletes a database webhook from Fillout. |
| [List Database Webhooks](actions/list-database-webhooks.md) | read | Retrieves database webhooks from Fillout. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a field in Fillout. |
| [Delete Field](actions/delete-field.md) | delete | Deletes a field from Fillout. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in Fillout. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Metadata](actions/get-form-metadata.md) | read | Retrieves metadata for a Fillout form. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Fillout. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a record in Fillout. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from Fillout. |
| [Get Record by ID](actions/get-record-by-id.md) | read | Retrieves a record by ID from Fillout. |
| [List Records](actions/list-records.md) | read | Retrieves records from a Fillout table. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in Fillout. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Submissions](actions/create-submissions.md) | create | Creates submissions for a Fillout form. |
| [Delete Submission by ID](actions/delete-submission-by-id.md) | delete | Deletes a submission by ID from Fillout. |
| [Get Submission by ID](actions/get-submission-by-id.md) | read | Retrieves a submission by ID from Fillout. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions for a Fillout form. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a table in Fillout. |
| [Delete Table](actions/delete-table.md) | delete | Deletes a table from Fillout. |
| [Update Table](actions/update-table.md) | update | Updates an existing table in Fillout. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Fillout. |
| [Remove Webhook](actions/remove-webhook.md) | delete | Deletes a webhook from Fillout. |

