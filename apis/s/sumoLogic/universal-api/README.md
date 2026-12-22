# <img src="https://images.mindcloud.co/apps/icons/sumo-logic_1776783205351.png" alt="Sumo Logic logo" width="28" height="28"> Sumo Logic: Universal API

Sumo Logic provides cloud-native log management, analytics, monitoring, and security intelligence APIs for working with users, roles, monitors, searches, fields, ingestion, and account configuration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sumoLogic/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sumologic.com/
- **Vendor API docs:** https://www.sumologic.com/help/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [List Tokens](actions/list-tokens.md) | read | Retrieves tokens from your Sumo Logic token library. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [List Access Keys](actions/list-access-keys.md) | read | Retrieves access keys from your Sumo Logic account. |
| [List Personal Access Keys](actions/list-personal-access-keys.md) | read | Retrieves access keys owned by your Sumo Logic user. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from the Sumo Logic App Catalog. |
| [List Apps V2](actions/list-apps-v2.md) | read | Retrieves apps from the Sumo Logic App Catalog. |

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [List Ingest Budgets](actions/list-ingest-budgets.md) | read | Retrieves ingest budgets from your Sumo Logic organization. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from your Sumo Logic organization. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Built-In Fields](actions/list-built-in-fields.md) | read | Retrieves built-in fields from your Sumo Logic account. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from your Sumo Logic account. |
| [List Dropped Fields](actions/list-dropped-fields.md) | read | Retrieves dropped fields from your Sumo Logic account. |

### Data Forwarding Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Log Data Forwarding Rules](actions/list-log-data-forwarding-rules.md) | read | Retrieves S3 data forwarding rules from Sumo Logic. |

### Dynamic Parsing Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Dynamic Parsing Rules](actions/list-dynamic-parsing-rules.md) | read | Retrieves dynamic parsing rules from your Sumo Logic organization. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Health Events](actions/list-health-events.md) | read | Retrieves unresolved health events from your Sumo Logic account. |

### Field Extraction Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Field Extraction Rules](actions/list-field-extraction-rules.md) | read | Retrieves field extraction rules from your Sumo Logic organization. |

### Partition

| Action | Operation | Description |
| --- | --- | --- |
| [List Partitions](actions/list-partitions.md) | read | Retrieves partitions from your Sumo Logic organization. |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Deletion Rules](actions/list-data-deletion-rules.md) | read | Retrieves data deletion rules from your Sumo Logic organization. |
| [List Data Masking Rules](actions/list-data-masking-rules.md) | read | Retrieves data masking rules from your Sumo Logic organization. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [List Log Searches](actions/list-log-searches.md) | read | Retrieves saved log searches from Sumo Logic. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from your Sumo Logic organization. |
| [List Roles V2](actions/list-roles-v2.md) | read | Retrieves roles from your Sumo Logic organization. |

### Service Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Accounts](actions/list-service-accounts.md) | read | Retrieves service accounts from your Sumo Logic organization. |

### Transformation Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Transformation Rules](actions/list-transformation-rules.md) | read | Retrieves transformation rules from your Sumo Logic organization. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from your Sumo Logic organization. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [List Scheduled Views](actions/list-scheduled-views.md) | read | Retrieves scheduled views from your Sumo Logic organization. |

