# <img src="https://images.mindcloud.co/apps/icons/dubsado_1773080251531.png" alt="Dubsado logo" width="28" height="28"> Dubsado: Universal API

Manage clients, projects, forms, and invoices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dubsado/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dubsado.com
- **Vendor API docs:** https://help.dubsado.com/en/articles/909872-connecting-with-zapier

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Zapier API Key](actions/validate-zapier-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dubsado/actions/validate-zapier-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Appointments (Session Required)](actions/list-calendar-appointments-session-required.md) | read |  |

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars (Session Required)](actions/list-calendars-session-required.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms (Session Required)](actions/list-forms-session-required.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Projects (Session Required)](actions/list-calendar-projects-session-required.md) | read |  |
| [List Projects (Session Required)](actions/list-projects-session-required.md) | read |  |

### Scheduler

| Action | Operation | Description |
| --- | --- | --- |
| [List Scheduler Dropdown Options (Session Required)](actions/list-scheduler-dropdown-options-session-required.md) | read |  |
| [List Schedulers (Session Required)](actions/list-schedulers-session-required.md) | read |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Status Funnel Leads (Session Required)](actions/list-lead-status-funnel-leads-session-required.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Templates (Session Required)](actions/list-form-templates-session-required.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Templates (Session Required)](actions/list-workflow-templates-session-required.md) | read |  |

### Zapier Key

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Zapier API Key](actions/validate-zapier-api-key.md) | read | Validates a Zapier API key in Dubsado. |

