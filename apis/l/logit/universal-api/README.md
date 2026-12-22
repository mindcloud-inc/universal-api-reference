# <img src="https://images.mindcloud.co/apps/icons/logit_1774907660352.png" alt="Logit logo" width="28" height="28"> Logit: Universal API

Manage Logit accounts, stacks, alerting, and pipeline configuration

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logit/latest
- **Category:** IT Operations / Observability
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://logit.io
- **Vendor API docs:** https://logit.io/docs/developer-api/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Logit. |

### Account Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Settings](actions/get-account-settings.md) | read | Retrieves account settings from Logit. |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stack Alert Rule](actions/create-stack-alert-rule.md) | create | Creates a new stack alert rule in Logit. |
| [Delete Stack Alert Rule](actions/delete-stack-alert-rule.md) | delete | Deletes an existing stack alert rule from Logit. |
| [Get Stack Alert Rule](actions/get-stack-alert-rule.md) | read | Retrieves a stack alert rule from Logit. |
| [Get Stack Alert Rule Status](actions/get-stack-alert-rule-status.md) | read | Retrieves stack alert rule status from Logit. |
| [List Alert Rule Templates](actions/list-alert-rule-templates.md) | read | Retrieves alert rule templates from Logit. |
| [List Stack Alerting Rules](actions/list-stack-alerting-rules.md) | read | Retrieves stack alerting rules from Logit. |
| [Test Stack Alert Rule](actions/test-stack-alert-rule.md) | read | Tests a stack alert rule in Logit. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Audit Log](actions/get-stack-audit-log.md) | read | Retrieves a stack audit log from Logit. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Ingestion Events](actions/get-stack-ingestion-events.md) | read | Retrieves stack ingestion events from Logit. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Ingestion Latency](actions/get-stack-ingestion-latency.md) | read | Retrieves stack ingestion latency from Logit. |
| [Get Stack Ingestion Metrics](actions/get-stack-ingestion-metrics.md) | read | Retrieves stack ingestion metrics from Logit. |
| [Get Stack Ingestion Spans](actions/get-stack-ingestion-spans.md) | read | Retrieves stack ingestion spans from Logit. |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Stack Pipeline Config](actions/apply-stack-pipeline-config.md) | update | Updates stack pipeline config in Logit. |
| [Get Stack Pipeline Config](actions/get-stack-pipeline-config.md) | read | Retrieves stack pipeline config from Logit. |
| [Get Stack Pipeline Config Validation](actions/get-stack-pipeline-config-validation.md) | read | Retrieves stack pipeline validation status from Logit. |
| [Restart Stack Pipeline](actions/restart-stack-pipeline.md) | update | Restarts a stack pipeline in Logit. |
| [Validate Stack Pipeline Config](actions/validate-stack-pipeline-config.md) | read | Validates stack pipeline config in Logit. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Diagnostics](actions/get-stack-diagnostics.md) | read | Retrieves stack diagnostics from Logit. |
| [Get Stack Ingestion History](actions/get-stack-ingestion-history.md) | read | Retrieves stack ingestion history from Logit. |

### Stack

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Overview](actions/get-stack-overview.md) | read | Retrieves a stack overview from Logit. |
| [List Account Stacks](actions/list-account-stacks.md) | read | Retrieves stacks for an account from Logit. |

### Stack Connection Detail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Connection Details](actions/get-stack-connection-details.md) | read | Retrieves stack connection details from Logit. |

### Stack Security

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Security](actions/get-stack-security.md) | read | Retrieves stack security details from Logit. |

### Stack Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Statistics](actions/get-stack-statistics.md) | read | Retrieves stack statistics from Logit. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stack Alerting Status](actions/get-stack-alerting-status.md) | read | Retrieves stack alerting status from Logit. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Teams](actions/list-account-teams.md) | read | Retrieves teams for an account from Logit. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves your profile from Logit. |
| [List Account Users](actions/list-account-users.md) | read | Retrieves users for an account from Logit. |

