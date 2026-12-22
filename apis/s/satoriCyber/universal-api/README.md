# <img src="https://images.mindcloud.co/apps/icons/idclcj-sf-at-1775068589300_1775068596166.png" alt="Satori Cyber logo" width="28" height="28"> Satori Cyber: Universal API

Security data access governance platform for managing data stores, access policies, datasets, and authorization analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/satoriCyber/latest
- **Category:** Content & Files / Storage
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://satoricyber.com
- **Vendor API docs:** https://app.satoricyber.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Datastores](actions/list-datastores.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satoriCyber/actions/list-datastores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "acc_123456"
  }
}'
```

## Actions (25)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Attributes](actions/get-account-attributes.md) | read | Retrieves attributes for an account in Satori Cyber. |
| [List Account Environments](actions/list-account-environments.md) | read | Retrieves environments for an account in Satori Cyber. |
| [List Account Roles](actions/list-account-roles.md) | read | Retrieves roles for an account in Satori Cyber. |
| [List Service Account Roles](actions/list-service-account-roles.md) | read | Retrieves roles for a service account in Satori Cyber. |
| [Search AWS Accounts](actions/search-aws-accounts.md) | read | Finds AWS accounts in Satori Cyber. |

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert](actions/get-alert.md) | read | Retrieves alert details from Satori Cyber. |
| [Search Alerts](actions/search-alerts.md) | read | Finds alerts in Satori Cyber. |

### Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authorization Analytics Metrics](actions/get-authorization-analytics-metrics.md) | read | Retrieves authorization analytics metrics from Satori Cyber. |
| [Search Authorization Analytics](actions/search-authorization-analytics.md) | read | Finds authorization analytics records in Satori Cyber. |

### Cluster

| Action | Operation | Description |
| --- | --- | --- |
| [Search Atlas Clusters](actions/search-atlas-clusters.md) | read | Finds Atlas clusters in Satori Cyber. |

### Data

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Access Rule History](actions/list-data-access-rule-history.md) | read | Retrieves data access rule history from Satori Cyber. |
| [List Data Access Rules Overview](actions/list-data-access-rules-overview.md) | read | Retrieves data access rule overviews from Satori Cyber. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dataset Access Details](actions/get-dataset-access-details.md) | read | Retrieves dataset access details from Satori Cyber. |
| [Get Dataset Connection Details](actions/get-dataset-connection-details.md) | read | Retrieves dataset connection details from Satori Cyber. |
| [Get Datastore State](actions/get-datastore-state.md) | read | Retrieves the state of a datastore in Satori Cyber. |
| [Search Datasets](actions/search-datasets.md) | read | Finds datasets in Satori Cyber. |

### Datastore

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discovered Datastore Count](actions/get-discovered-datastore-count.md) | read | Retrieves the discovered datastore count from Satori Cyber. |
| [List Datastores](actions/list-datastores.md) | read | Retrieves datastore records from Satori Cyber. |

### Directory

| Action | Operation | Description |
| --- | --- | --- |
| [List Directory Groups](actions/list-directory-groups.md) | read | Retrieves directory groups from Satori Cyber. |
| [Search Directory Group Suggestions](actions/search-directory-group-suggestions.md) | read | Finds directory group suggestions in Satori Cyber. |
| [Search Directory Member Suggestions](actions/search-directory-member-suggestions.md) | read | Finds directory member suggestions in Satori Cyber. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Search GCP Projects](actions/search-gcp-projects.md) | read | Finds GCP projects in Satori Cyber. |

### Security

| Action | Operation | Description |
| --- | --- | --- |
| [Get Security Policy Statistics](actions/get-security-policy-statistics.md) | read | Retrieves security policy statistics from Satori Cyber. |

### Taxonomy

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Taxonomy](actions/list-custom-taxonomy.md) | read | Retrieves custom taxonomy terms from Satori Cyber. |
| [List Satori Taxonomy](actions/list-satori-taxonomy.md) | read | Retrieves Satori taxonomy terms from Satori Cyber. |

