# ActivityInfo: Universal API

ActivityInfo is an information management platform for monitoring and evaluation, reporting, case management, and data collection workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/activityInfo/latest
- **Category:** Productivity / Project Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.activityinfo.org
- **Vendor API docs:** https://www.activityinfo.org/support/docs/api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping ActivityInfo](actions/ping-activity-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/ping-activity-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Download Attachment](actions/download-attachment.md) | read | Downloads an attachment from an ActivityInfo record. |

### Audit Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Audit Database](actions/audit-database.md) | read | Retrieves audit entries for an ActivityInfo database. |

### Billing Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Billing Account](actions/get-database-billing-account.md) | read | Retrieves a database's billing account from ActivityInfo. |

### Billing Account Database

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Account Databases](actions/list-billing-account-databases.md) | read | Retrieves databases for an ActivityInfo billing account. |

### Billing Account Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Account Domains](actions/list-billing-account-domains.md) | read | Retrieves domains for an ActivityInfo billing account. |

### Billing Account User

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Account Users](actions/list-billing-account-users.md) | read | Retrieves users for an ActivityInfo billing account. |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [List Databases](actions/list-databases.md) | read | Retrieves available databases from your ActivityInfo account. |

### Database Problem

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Problems](actions/get-database-problems.md) | read | Retrieves reported database problems from ActivityInfo. |

### Database Resource Grant

| Action | Operation | Description |
| --- | --- | --- |
| [List Database User Grants On Resource](actions/list-database-user-grants-on-resource.md) | read | Retrieves user grants for an ActivityInfo database resource. |

### Database Tree

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Tree](actions/get-database-tree.md) | read | Retrieves a database tree from ActivityInfo. |

### Database User

| Action | Operation | Description |
| --- | --- | --- |
| [List Database Users](actions/list-database-users.md) | read | Retrieves users for a specific ActivityInfo database. |

### Form Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Records](actions/list-form-records.md) | read | Retrieves records from a specific ActivityInfo form. |

### Form Row

| Action | Operation | Description |
| --- | --- | --- |
| [Query Form Rows](actions/query-form-rows.md) | read | Queries rows for a specific ActivityInfo form. |

### Form Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Schema](actions/get-form-schema.md) | read | Retrieves a form schema from ActivityInfo. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves a job's status from ActivityInfo. |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping ActivityInfo](actions/ping-activity-info.md) | read | Checks whether the ActivityInfo API is reachable. |

### Pivot Result

| Action | Operation | Description |
| --- | --- | --- |
| [Pivot Query](actions/pivot-query.md) | read | Retrieves pivot query results from ActivityInfo. |

### Query Column

| Action | Operation | Description |
| --- | --- | --- |
| [Query Columns](actions/query-columns.md) | read | Queries column data from ActivityInfo form sources. |

### Query Row

| Action | Operation | Description |
| --- | --- | --- |
| [Query Rows](actions/query-rows.md) | read | Queries rows from ActivityInfo form data. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record](actions/get-record.md) | read | Retrieves a record from an ActivityInfo form. |

### Record History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record History](actions/get-record-history.md) | read | Retrieves a record's history from ActivityInfo. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a specific report from ActivityInfo. |
| [List Reports](actions/list-reports.md) | read | Retrieves available reports from your ActivityInfo account. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Resources](actions/search-resources.md) | read | Finds resources in ActivityInfo by search query. |

### Translation Dictionary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Database Translations](actions/get-database-translations.md) | read | Retrieves ActivityInfo translations by dictionary and language. |

