# <img src="https://images.mindcloud.co/apps/icons/bs-2-2_1777486037973.png" alt="Better Stack Uptime logo" width="28" height="28"> Better Stack Uptime: Universal API

Monitor services, manage incidents, and share status pages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/betterStackUptime/latest
- **Category:** IT Operations / Observability
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://betterstack.com/uptime
- **Vendor API docs:** https://betterstack.com/docs/uptime/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Heartbeat](actions/get-heartbeat.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/get-heartbeat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "heartbeatId": "string"
  }
}'
```

## Actions (28)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment on an incident in Better Stack Uptime. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments for an incident in Better Stack Uptime. |

### Escalation Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Create Escalation Policy](actions/create-escalation-policy.md) | create | Creates a new escalation policy in Better Stack Uptime. |
| [List Escalation Policies](actions/list-escalation-policies.md) | read | Retrieves escalation policies from Better Stack Uptime. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Incident](actions/acknowledge-incident.md) | update | Acknowledges an ongoing incident in Better Stack Uptime. |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in Better Stack Uptime. |
| [Get Incident](actions/get-incident.md) | read | Retrieves an incident from Better Stack Uptime. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves incidents from Better Stack Uptime. |
| [Resolve Incident](actions/resolve-incident.md) | update | Resolves an ongoing incident in Better Stack Uptime. |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitors](actions/list-monitors.md) | read | Retrieves monitors from Better Stack Uptime. |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create | Creates a new monitor in Better Stack Uptime. |
| [Delete Monitor](actions/delete-monitor.md) | delete | Deletes an existing monitor from Better Stack Uptime. |
| [Get Monitor](actions/get-monitor.md) | read | Retrieves a monitor from Better Stack Uptime. |
| [Get Monitor Availability Summary](actions/get-monitor-availability-summary.md) | read | Retrieves an availability summary for a monitor in Better Stack Uptime. |
| [Get Monitor Response Times](actions/get-monitor-response-times.md) | read | Retrieves response times for a monitor in Better Stack Uptime. |
| [Update Monitor](actions/update-monitor.md) | update | Updates an existing monitor in Better Stack Uptime. |

### On-call Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create On-Call Calendar](actions/create-on-call-calendar.md) | create | Creates a new on-call schedule in Better Stack Uptime. |
| [Get On-Call Calendar](actions/get-on-call-calendar.md) | read | Retrieves an on-call schedule from Better Stack Uptime. |
| [List On-Call Calendars](actions/list-on-call-calendars.md) | read | Retrieves on-call schedules from Better Stack Uptime. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Heartbeat](actions/create-heartbeat.md) | create | Creates a new heartbeat in Better Stack Uptime. |
| [Delete Heartbeat](actions/delete-heartbeat.md) | delete | Deletes an existing heartbeat from Better Stack Uptime. |
| [Get Heartbeat](actions/get-heartbeat.md) | read | Retrieves a heartbeat from Better Stack Uptime. |
| [Get Heartbeat Availability Summary](actions/get-heartbeat-availability-summary.md) | read | Retrieves an availability summary for a heartbeat in Better Stack Uptime. |
| [List Heartbeats](actions/list-heartbeats.md) | read | Retrieves heartbeats from Better Stack Uptime. |
| [Update Heartbeat](actions/update-heartbeat.md) | update | Updates an existing heartbeat in Better Stack Uptime. |

### Status Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Status Page](actions/create-status-page.md) | create | Creates a new status page in Better Stack Uptime. |
| [Get Status Page](actions/get-status-page.md) | read | Retrieves a status page from Better Stack Uptime. |
| [List Status Pages](actions/list-status-pages.md) | read | Retrieves status pages from Better Stack Uptime. |

