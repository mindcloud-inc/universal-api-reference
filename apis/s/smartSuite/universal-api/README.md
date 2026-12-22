# <img src="https://images.mindcloud.co/apps/icons/smart-suite_1773684321216.png" alt="SmartSuite logo" width="28" height="28"> SmartSuite: Universal API

Manage workflows, records, and business operations in SmartSuite

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartSuite/latest
- **Category:** Productivity / Project Management
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smartsuite.com
- **Vendor API docs:** https://developers.smartsuite.com/docs/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Solutions](actions/list-solutions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/list-solutions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a new comment in SmartSuite. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from SmartSuite. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Field](actions/add-field.md) | create | Creates a new field in SmartSuite. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from SmartSuite. |
| [Update Field](actions/update-field.md) | update | Updates an existing field in SmartSuite. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File URL](actions/get-file-url.md) | read | Retrieves a shared file URL from SmartSuite. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Attach File](actions/attach-file.md) | update | Attaches a file to a SmartSuite record. |
| [Bulk Add Records](actions/bulk-add-records.md) | create | Creates multiple records in SmartSuite. |
| [Bulk Delete Records](actions/bulk-delete-records.md) | delete | Deletes existing records from SmartSuite in bulk. |
| [Bulk Update Records](actions/bulk-update-records.md) | update | Updates existing records in SmartSuite in bulk. |
| [Create Record](actions/create-record.md) | create | Creates a new record in SmartSuite. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from SmartSuite. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from SmartSuite. |
| [Get Records For View](actions/get-records-for-view.md) | read | Retrieves records for a SmartSuite view. |
| [List Deleted Records](actions/list-deleted-records.md) | read | Retrieves deleted records from SmartSuite. |
| [Restore Deleted Record](actions/restore-deleted-record.md) | update | Restores a deleted record in SmartSuite. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in SmartSuite. |

### Solution

| Action | Operation | Description |
| --- | --- | --- |
| [Create Solution](actions/create-solution.md) | create | Creates a new solution in SmartSuite. |
| [Duplicate Solution](actions/duplicate-solution.md) | create | Creates a duplicate of a solution in SmartSuite. |
| [Get Solution](actions/get-solution.md) | read | Retrieves a solution from SmartSuite. |
| [List Solutions](actions/list-solutions.md) | read | Retrieves solutions from SmartSuite. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table](actions/create-table.md) | create | Creates a new table in SmartSuite. |
| [Get Table](actions/get-table.md) | read | Retrieves a table from SmartSuite. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from SmartSuite. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [Create View](actions/create-view.md) | create | Creates a new view in SmartSuite. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in SmartSuite. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from SmartSuite. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from SmartSuite. |

