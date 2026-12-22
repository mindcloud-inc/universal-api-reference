# <img src="https://images.mindcloud.co/apps/icons/ceaddfe9-0440-4090-84ea-b19182e0ad20-4_1776362970441.png" alt="UptimeRobot logo" width="28" height="28"> UptimeRobot: Universal API

Manage UptimeRobot monitors, alerts, maintenance windows, and status pages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uptimeRobot/latest
- **Category:** IT Operations / Observability
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uptimerobot.com
- **Vendor API docs:** https://uptimerobot.com/api/legacy/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uptimeRobot/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details and monitor counts from UptimeRobot. |

### Alert Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Contacts](actions/get-alert-contacts.md) | read | Retrieves alert contacts and details from UptimeRobot. |
| [Update Alert Contact](actions/update-alert-contact.md) | update | Updates an existing alert contact in UptimeRobot. |

### Maintenance Window

| Action | Operation | Description |
| --- | --- | --- |
| [Create Maintenance Window](actions/create-maintenance-window.md) | create | Creates a new maintenance window in UptimeRobot. |
| [Delete Maintenance Window](actions/delete-maintenance-window.md) | delete | Deletes an existing maintenance window from UptimeRobot. |
| [Get Maintenance Windows](actions/get-maintenance-windows.md) | read | Retrieves maintenance windows and details from UptimeRobot. |
| [Update Maintenance Window](actions/update-maintenance-window.md) | update | Updates an existing maintenance window in UptimeRobot. |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create | Creates a new monitor in UptimeRobot. |
| [Delete Monitor](actions/delete-monitor.md) | delete | Deletes an existing monitor from UptimeRobot. |
| [Get Monitors](actions/get-monitors.md) | read | Retrieves monitors and monitoring details from UptimeRobot. |
| [Reset Monitor](actions/reset-monitor.md) | update | Resets an existing monitor's stats and response times in UptimeRobot. |
| [Update Monitor](actions/update-monitor.md) | update | Updates an existing monitor in UptimeRobot. |

### Public Status Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public Status Pages](actions/get-public-status-pages.md) | read | Retrieves public status pages from UptimeRobot. |
| [Update Public Status Page](actions/update-public-status-page.md) | update | Updates an existing public status page in UptimeRobot. |

