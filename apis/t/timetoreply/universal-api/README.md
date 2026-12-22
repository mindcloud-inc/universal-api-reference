# <img src="https://images.mindcloud.co/apps/icons/timetoreply_1775667859088.png" alt="Timetoreply logo" width="28" height="28"> Timetoreply: Universal API

Track, analyze, and improve team email response performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timetoreply/latest
- **Category:** Support / Ticketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://timetoreply.com/
- **Vendor API docs:** https://portal.timetoreply.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Alerts](actions/list-agent-alerts.md) | read |  |
| [List Alerts](actions/list-alerts.md) | read |  |

### Comparative Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comparative Report](actions/get-comparative-report.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read |  |

### Contact Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Groups](actions/list-contact-groups.md) | read |  |

### Contacts Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contacts Report](actions/get-contacts-report.md) | read |  |

### Conversation Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversation Logs](actions/list-conversation-logs.md) | read |  |

### Group Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Mailboxes](actions/list-group-mailboxes.md) | read |  |

### Group Mailboxes Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Mailboxes Report](actions/get-group-mailboxes-report.md) | read |  |

### Interactions Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interactions Report](actions/get-interactions-report.md) | read |  |

### Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [List Mailboxes](actions/list-mailboxes.md) | read |  |

### Message Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Logs](actions/list-message-logs.md) | read |  |

### Overview Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Overview Report](actions/get-overview-report.md) | read |  |

### Productivity Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Productivity Report](actions/get-productivity-report.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read |  |

### Sla Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get SLA Report](actions/get-sla-report.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### Teams Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Teams Report](actions/get-teams-report.md) | read |  |

### Trend Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trend Report](actions/get-trend-report.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

