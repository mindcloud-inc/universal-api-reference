# <img src="https://images.mindcloud.co/apps/icons/server-avatar_1776367813742.png" alt="ServerAvatar logo" width="28" height="28"> ServerAvatar: Universal API

Manage servers, applications, databases, backups, and SSL certificates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/serverAvatar/latest
- **Category:** IT Operations / DevOps
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.serveravatar.com
- **Vendor API docs:** https://serveravatar.com/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [List Server Alerts](actions/list-server-alerts.md) | read | Retrieves server alerts from ServerAvatar. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application](actions/get-application.md) | read | Retrieves an application from ServerAvatar. |
| [List Organization Applications](actions/list-organization-applications.md) | read | Retrieves organization applications from ServerAvatar. |
| [List Server Applications](actions/list-server-applications.md) | read | Retrieves server applications from ServerAvatar. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Databases](actions/list-organization-databases.md) | read | Retrieves organization databases from ServerAvatar. |
| [List Server Databases](actions/list-server-databases.md) | read | Retrieves server databases from ServerAvatar. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from ServerAvatar. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from ServerAvatar. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Server Services](actions/list-server-services.md) | read | Retrieves server services from ServerAvatar. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Log Sizes](actions/get-application-log-sizes.md) | read | Retrieves application log sizes from ServerAvatar. |
| [Get Application SFTP Credentials](actions/get-application-sftp-credentials.md) | read | Retrieves application SFTP credentials from ServerAvatar. |
| [Get Firewall Status](actions/get-firewall-status.md) | read | Retrieves firewall details from ServerAvatar. |
| [Get Server](actions/get-server.md) | read | Retrieves a server from ServerAvatar. |
| [Get Server Logs](actions/get-server-logs.md) | read | Retrieves server logs from ServerAvatar. |
| [Get Server Resource Usage](actions/get-server-resource-usage.md) | read | Retrieves server resource usage from ServerAvatar. |
| [Get Server Status](actions/get-server-status.md) | read | Retrieves server status from ServerAvatar. |
| [Get Server Summary](actions/get-server-summary.md) | read | Retrieves a server summary from ServerAvatar. |
| [Get SSL Certificate](actions/get-ssl-certificate.md) | read | Retrieves an SSL certificate from ServerAvatar. |
| [List Application Domains](actions/list-application-domains.md) | read | Retrieves application domains from ServerAvatar. |
| [List Backup Presets](actions/list-backup-presets.md) | read | Retrieves backup presets from ServerAvatar. |
| [List Backups](actions/list-backups.md) | read | Retrieves backups from ServerAvatar. |
| [List Connected Server Providers](actions/list-connected-server-providers.md) | read | Retrieves connected server providers from ServerAvatar. |
| [List Cronjobs](actions/list-cronjobs.md) | read | Retrieves cronjobs from ServerAvatar. |
| [List Git Providers](actions/list-git-providers.md) | read | Retrieves Git providers from ServerAvatar. |
| [List Server Provider Regions](actions/list-server-provider-regions.md) | read | Retrieves server provider regions from ServerAvatar. |
| [List Servers](actions/list-servers.md) | read | Retrieves servers from ServerAvatar. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Application Users](actions/list-application-users.md) | read | Retrieves application users from ServerAvatar. |
| [List Database Users](actions/list-database-users.md) | read | Retrieves database users from ServerAvatar. |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves organization members from ServerAvatar. |

