# <img src="https://images.mindcloud.co/apps/icons/download-3_1775832140632.jpeg" alt="InfluxDB Cloud logo" width="28" height="28"> InfluxDB Cloud: Universal API

InfluxDB Cloud is InfluxData's managed time series database and API for buckets, organizations, users, tasks, labels, authorizations, and related administration endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/influxDBCloud/latest
- **Category:** IT Operations / Database
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.influxdata.com/products/influxdb-cloud/
- **Vendor API docs:** https://docs.influxdata.com/influxdb/cloud/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Buckets](actions/list-buckets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/influxDBCloud/actions/list-buckets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "{{credentials.orgId}}"
  }
}'
```

## Actions (29)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authorization](actions/get-authorization.md) | read | Retrieves an authorization from InfluxDB Cloud. |
| [List Authorizations](actions/list-authorizations.md) | read | Retrieves authorizations from InfluxDB Cloud. |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from InfluxDB Cloud. |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bucket](actions/get-bucket.md) | read | Retrieves a bucket from InfluxDB Cloud. |
| [List Buckets](actions/list-buckets.md) | read | Retrieves buckets from InfluxDB Cloud. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from InfluxDB Cloud. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bucket Labels](actions/get-bucket-labels.md) | read | Retrieves bucket labels from InfluxDB Cloud. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from InfluxDB Cloud. |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [List Telegrafs](actions/list-telegrafs.md) | read | Retrieves Telegrafs from InfluxDB Cloud. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from InfluxDB Cloud. |
| [Get Organization Limits](actions/get-organization-limits.md) | read | Retrieves organization limits from InfluxDB Cloud. |
| [Get Organization Usage](actions/get-organization-usage.md) | read | Retrieves organization usage from InfluxDB Cloud. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from InfluxDB Cloud. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Secrets](actions/get-organization-secrets.md) | read | Retrieves organization secrets from InfluxDB Cloud. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flags](actions/get-flags.md) | read | Retrieves feature flags from InfluxDB Cloud. |
| [Get Query Suggestions](actions/get-query-suggestions.md) | read | Retrieves query suggestions from InfluxDB Cloud. |
| [Get Setup Status](actions/get-setup-status.md) | read | Retrieves setup status from InfluxDB Cloud. |
| [List Checks](actions/list-checks.md) | read | Retrieves checks from InfluxDB Cloud. |
| [List Notification Endpoints](actions/list-notification-endpoints.md) | read | Retrieves notification endpoints from InfluxDB Cloud. |
| [List Notification Rules](actions/list-notification-rules.md) | read | Retrieves notification rules from InfluxDB Cloud. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from InfluxDB Cloud. |
| [List Variables](actions/list-variables.md) | read | Retrieves variables from InfluxDB Cloud. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bucket Members](actions/get-bucket-members.md) | read | Retrieves bucket members from InfluxDB Cloud. |
| [Get Bucket Owners](actions/get-bucket-owners.md) | read | Retrieves bucket owners from InfluxDB Cloud. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from InfluxDB Cloud. |
| [Get Organization Members](actions/get-organization-members.md) | read | Retrieves organization members from InfluxDB Cloud. |
| [Get Organization Owners](actions/get-organization-owners.md) | read | Retrieves organization owners from InfluxDB Cloud. |
| [Get User](actions/get-user.md) | read | Retrieves a user from InfluxDB Cloud. |
| [List Users](actions/list-users.md) | read | Retrieves users from InfluxDB Cloud. |

