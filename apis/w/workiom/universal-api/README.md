# <img src="https://images.mindcloud.co/apps/icons/images_1774543881490.png" alt="Workiom logo" width="28" height="28"> Workiom: Universal API

Production-ready wrapper for the Workiom API key REST API, covering apps, lists, fields, views, and records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/workiom/latest
- **Category:** Content & Files / Storage
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.workiom.com
- **Vendor API docs:** https://api.workiom.com/swagger/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workiom/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Apps

| Action | Operation | Description |
| --- | --- | --- |
| [Get App](actions/get-app.md) | read | Retrieves an app from your Workiom workspace. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from your Workiom workspace. |

### Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new custom field in Workiom. |
| [Get Field](actions/get-field.md) | read | Retrieves a custom field from your Workiom workspace. |
| [List Fields](actions/list-fields.md) | read | Retrieves custom fields from your Workiom workspace. |
| [Update Field](actions/update-field.md) | update | Updates an existing custom field in Workiom. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in your Workiom workspace. |
| [Get List](actions/get-list.md) | read | Retrieves a list from your Workiom workspace. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from your Workiom workspace. |
| [Update List](actions/update-list.md) | update | Updates an existing list in your Workiom workspace. |

### Records

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in your Workiom workspace. |
| [Delete Record](actions/delete-record.md) | delete | Deletes an existing record from your Workiom workspace. |
| [Get App Records Count](actions/get-app-records-count.md) | read | Retrieves an app's record count from Workiom. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from your Workiom workspace. |
| [Get Summary](actions/get-summary.md) | read | Retrieves record summary data from your Workiom workspace. |
| [List Records](actions/list-records.md) | read | Retrieves records from your Workiom workspace. |
| [List Records by Field Value](actions/list-records-by-field-value.md) | read | Finds records in Workiom by field value. |
| [List Records With Dependency](actions/list-records-with-dependency.md) | read | Retrieves records with dependency data from Workiom. |
| [Lookup Records](actions/lookup-records.md) | read | Finds records in Workiom by lookup criteria. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in your Workiom workspace. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Create View](actions/create-view.md) | create | Creates a new view in your Workiom workspace. |
| [Get View](actions/get-view.md) | read | Retrieves a view from your Workiom workspace. |
| [List Views](actions/list-views.md) | read | Retrieves views from your Workiom workspace. |
| [Update View](actions/update-view.md) | update | Updates an existing view in your Workiom workspace. |

