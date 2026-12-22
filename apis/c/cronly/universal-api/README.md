# <img src="https://images.mindcloud.co/apps/icons/cronly_1775150351419.png" alt="Cronly logo" width="28" height="28"> Cronly: Universal API

Monitor cron jobs, manage projects, and receive notifications for failures and recoveries.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cronly/latest
- **Category:** IT Operations / Observability
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cronly.app/
- **Vendor API docs:** https://docs.cronly.app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cronly/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Server](actions/create-server.md) | create |  |
| [Get Server](actions/get-server.md) | read |  |
| [List Servers](actions/list-servers.md) | read |  |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create SSL Certificate Monitor](actions/create-ssl-certificate-monitor.md) | create |  |
| [Delete SSL Certificate Monitor](actions/delete-ssl-certificate-monitor.md) | delete |  |
| [Get SSL Certificate Monitor](actions/get-ssl-certificate-monitor.md) | read |  |
| [List SSL Certificate Monitors](actions/list-ssl-certificate-monitors.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create Backup](actions/create-backup.md) | create |  |
| [Delete Backup](actions/delete-backup.md) | delete |  |
| [Get Backup](actions/get-backup.md) | read |  |
| [List Backups](actions/list-backups.md) | read |  |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job Monitor](actions/create-job-monitor.md) | create |  |
| [Delete Job Monitor](actions/delete-job-monitor.md) | delete |  |
| [Get Job Monitor](actions/get-job-monitor.md) | read |  |
| [List Job Monitors](actions/list-job-monitors.md) | read |  |
| [Send Monitor Pulse](actions/send-monitor-pulse.md) | update |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

