# <img src="https://images.mindcloud.co/apps/icons/wufoo_1772822043281.png" alt="Wufoo logo" width="28" height="28"> Wufoo: Universal API

Build forms, collect entries, accept payments, and review reports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wufoo/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wufoo.com/
- **Vendor API docs:** https://wufoo.github.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Wufoo by identifier. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Wufoo. |

### Form Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Comments](actions/list-form-comments.md) | read | Retrieves comments from a specific Wufoo form. |

### Form Comment Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Form Comments](actions/count-form-comments.md) | read | Retrieves the comment count for a Wufoo form. |

### Form Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Entries](actions/list-form-entries.md) | read | Retrieves entries from a specific Wufoo form. |
| [Submit Form Entry](actions/submit-form-entry.md) | create | Creates a new entry in a specific Wufoo form. |

### Form Entry Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Form Entries](actions/count-form-entries.md) | read | Retrieves the entry count for a Wufoo form. |

### Form Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Fields](actions/list-form-fields.md) | read | Retrieves fields from a specific Wufoo form. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a report from Wufoo by identifier. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Wufoo. |

### Report Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Entries](actions/list-report-entries.md) | read | Retrieves entries from a specific Wufoo report. |

### Report Entry Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Report Entries](actions/count-report-entries.md) | read | Retrieves the entry count for a Wufoo report. |

### Report Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Fields](actions/list-report-fields.md) | read | Retrieves fields from a specific Wufoo report. |

### Report Widget

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Widgets](actions/list-report-widgets.md) | read | Retrieves widgets from a specific Wufoo report. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Wufoo. |

