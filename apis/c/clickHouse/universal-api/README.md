# <img src="https://images.mindcloud.co/apps/icons/clickhouse-original-512px_1776375098232.png" alt="ClickHouse logo" width="28" height="28"> ClickHouse: Universal API

ClickHouse Cloud is a managed analytical database platform for creating, managing, monitoring, and securing ClickHouse services and related cloud resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clickHouse/latest
- **Category:** IT Operations / Database
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clickhouse.com
- **Vendor API docs:** https://clickhouse.com/docs/cloud/manage/api/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organizations](actions/get-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read |  |
| [List Activities](actions/list-activities.md) | read |  |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key](actions/get-api-key.md) | read |  |
| [List API Keys](actions/list-api-keys.md) | read |  |

### Backup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service Backup](actions/get-service-backup.md) | read |  |
| [List Service Backups](actions/list-service-backups.md) | read |  |

### Backup Bucket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Backup Bucket](actions/get-backup-bucket.md) | read |  |

### Backup Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Backup Configuration](actions/get-backup-configuration.md) | read |  |

### Clickpipe

| Action | Operation | Description |
| --- | --- | --- |
| [Get ClickPipe](actions/get-click-pipe.md) | read |  |
| [List ClickPipes](actions/list-click-pipes.md) | read |  |

### Clickpipe Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get ClickPipe Settings](actions/get-click-pipe-settings.md) | read |  |

### Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Private Endpoint Configuration](actions/get-private-endpoint-configuration.md) | read |  |
| [Get Service Query Endpoint](actions/get-service-query-endpoint.md) | read |  |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invitation](actions/get-invitation.md) | read |  |
| [List Invitations](actions/list-invitations.md) | read |  |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Metrics](actions/get-organization-metrics.md) | read |  |
| [Get Service Metrics](actions/get-service-metrics.md) | read |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [Get Organizations](actions/get-organizations.md) | read |  |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read |  |
| [List Services](actions/list-services.md) | read |  |

### Usage Cost

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage Costs](actions/get-usage-costs.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Member](actions/get-organization-member.md) | read |  |
| [List Organization Members](actions/list-organization-members.md) | read |  |

