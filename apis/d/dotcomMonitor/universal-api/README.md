# <img src="https://images.mindcloud.co/apps/icons/dotcom-monitor_1775079655840.png" alt="Dotcom Monitor logo" width="28" height="28"> Dotcom Monitor: Universal API

Dotcom Monitor lets teams manage monitoring devices, tasks, alerts, filters, notification groups, and related configuration through the Dotcom-Monitor Web API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dotcomMonitor/latest
- **Category:** IT Operations / Observability
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dotcom-monitor.com/
- **Vendor API docs:** https://www.dotcom-monitor.com/wiki/knowledge-base-category/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate](actions/authenticate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotcomMonitor/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit Event Info](actions/get-audit-event-info.md) | read | Retrieves audit event details from Dotcom Monitor. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Filter Info](actions/get-filter-info.md) | read | Retrieves filter details from Dotcom Monitor. |
| [List Audit Objects](actions/list-audit-objects.md) | read | Retrieves audit objects from Dotcom Monitor. |
| [List Crypts](actions/list-crypts.md) | read | Retrieves secure vault crypts from Dotcom Monitor. |
| [List Filters](actions/list-filters.md) | read | Retrieves saved filters from Dotcom Monitor. |
| [List Monitoring Frequencies](actions/list-monitoring-frequencies.md) | read | Retrieves monitoring frequencies for a platform from Dotcom Monitor. |
| [List Monitoring Platforms](actions/list-monitoring-platforms.md) | read | Retrieves monitoring platforms from Dotcom Monitor. |
| [List Schedulers](actions/list-schedulers.md) | read | Retrieves configured schedulers from Dotcom Monitor. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Device](actions/delete-device.md) | delete | Deletes an existing device from Dotcom Monitor. |
| [Disable Alerts for Device](actions/disable-alerts-for-device.md) | update | Disables alerts for a device in Dotcom Monitor temporarily. |
| [Get Device Info](actions/get-device-info.md) | read | Retrieves device details from Dotcom Monitor. |
| [List Devices by Platform](actions/list-devices-by-platform.md) | read | Retrieves devices for a monitoring platform from Dotcom Monitor. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Group Info](actions/get-notification-group-info.md) | read | Retrieves notification group details from Dotcom Monitor. |
| [List Notification Groups](actions/list-notification-groups.md) | read | Retrieves notification groups from Dotcom Monitor. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitoring Locations](actions/list-monitoring-locations.md) | read | Retrieves monitoring locations for a platform from Dotcom Monitor. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read | Authenticates with Dotcom Monitor and starts a session. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Dotcom Monitor. |
| [Get Task Info](actions/get-task-info.md) | read | Retrieves task details from Dotcom Monitor. |
| [List Tasks by Device](actions/list-tasks-by-device.md) | read | Retrieves tasks for a device from Dotcom Monitor. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Alert Templates](actions/list-alert-templates.md) | read | Retrieves alert templates from Dotcom Monitor. |

