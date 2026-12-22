# <img src="https://images.mindcloud.co/apps/icons/favicon-www-smapone-com-48x48_1777908861887.png" alt="smapOne logo" width="28" height="28"> smapOne: Universal API

Retrieve smapOne smaps, versions, records, files, tasks, datasources, categories, and SCIM users/groups through the smapOne platform REST APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smapOne/latest
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smapone.com
- **Vendor API docs:** https://platform.smapone.com/swagger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List smaps](actions/list-smaps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smaps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get account](actions/get-account.md) | read | Retrieves the current account from smapOne. |

### Account Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get account stats](actions/get-account-stats.md) | read | Retrieves account statistics from smapOne. |

### Category Smaps

| Action | Operation | Description |
| --- | --- | --- |
| [Get category smaps](actions/get-category-smaps.md) | read | Retrieves smaps in a category from smapOne. |

### Data Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete record](actions/delete-record.md) | delete | Deletes an existing data record from smapOne. |
| [Get record](actions/get-record.md) | read | Retrieves a data record from smapOne. |
| [List records](actions/list-records.md) | read | Retrieves data records from smapOne. |

### Data Records

| Action | Operation | Description |
| --- | --- | --- |
| [Delete records](actions/delete-records.md) | delete | Deletes data records from a smapOne version. |

### Datasource

| Action | Operation | Description |
| --- | --- | --- |
| [Get datasource](actions/get-datasource.md) | read | Retrieves a data source from smapOne. |
| [List datasources](actions/list-datasources.md) | read | Retrieves data sources from smapOne. |

### Datasource Values

| Action | Operation | Description |
| --- | --- | --- |
| [Get datasource values](actions/get-datasource-values.md) | read | Retrieves data source values from smapOne. |

### Datasource Version

| Action | Operation | Description |
| --- | --- | --- |
| [List datasource versions](actions/list-datasource-versions.md) | read | Retrieves data source versions from smapOne. |

### Record File

| Action | Operation | Description |
| --- | --- | --- |
| [Get record file](actions/get-record-file.md) | read | Retrieves a record file from smapOne. |
| [List record files](actions/list-record-files.md) | read | Retrieves record file metadata from smapOne. |

### Smap

| Action | Operation | Description |
| --- | --- | --- |
| [Get smap](actions/get-smap.md) | read | Retrieves a smap from smapOne. |
| [List smaps](actions/list-smaps.md) | read | Retrieves smaps from smapOne. |

### Smap Category

| Action | Operation | Description |
| --- | --- | --- |
| [List categories](actions/list-categories.md) | read | Retrieves smap categories from smapOne. |

### Smap Category Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Get smap categories](actions/get-smap-categories.md) | read | Retrieves categories for a smap from smapOne. |

### Smap Overview

| Action | Operation | Description |
| --- | --- | --- |
| [List smap overview](actions/list-smap-overview.md) | read | Retrieves smap overview metadata from smapOne. |

### Smap Template

| Action | Operation | Description |
| --- | --- | --- |
| [List templates](actions/list-templates.md) | read | Retrieves smap templates from smapOne. |

### Smap Version

| Action | Operation | Description |
| --- | --- | --- |
| [List smap versions](actions/list-smap-versions.md) | read | Retrieves smap versions from smapOne. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create task](actions/create-task.md) | create | Creates a new task in smapOne. |
| [Update task state](actions/update-task-state.md) | update | Updates an existing task state in smapOne. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List users](actions/list-users.md) | read | Retrieves users from smapOne. |

