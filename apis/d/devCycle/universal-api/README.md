# <img src="https://images.mindcloud.co/apps/icons/dev-cycle_1775160737199.png" alt="DevCycle logo" width="28" height="28"> DevCycle: Universal API

Manage DevCycle projects, environments, features, variables, audiences, metrics, webhooks, and related configuration through the DevCycle Management API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/devCycle/latest
- **Category:** IT Operations / DevOps
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://devcycle.com
- **Vendor API docs:** https://docs.devcycle.com/management-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Environments](actions/list-environments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devCycle/actions/list-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "mindcloud"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from DevCycle. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [List Feature Audit Entries](actions/list-feature-audit-entries.md) | read | Retrieves audit entries for a feature from DevCycle. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Property](actions/get-custom-property.md) | read | Retrieves a custom property from DevCycle. |
| [Get Variable](actions/get-variable.md) | read | Retrieves a variable from DevCycle. |
| [List Custom Properties](actions/list-custom-properties.md) | read | Retrieves custom properties from DevCycle. |
| [List Variables](actions/list-variables.md) | read | Retrieves variables from DevCycle. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature Overrides](actions/get-feature-overrides.md) | read | Retrieves overrides for a feature from DevCycle. |
| [Get Feature Variation](actions/get-feature-variation.md) | read | Retrieves a feature variation from DevCycle. |
| [List Feature Configurations](actions/list-feature-configurations.md) | read | Retrieves configurations for a feature from DevCycle. |
| [List Feature Variations](actions/list-feature-variations.md) | read | Retrieves feature variations from DevCycle. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment](actions/get-environment.md) | read | Retrieves an environment from DevCycle. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from DevCycle. |

### Feature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature](actions/get-feature.md) | read | Retrieves a feature from DevCycle. |
| [List Features](actions/list-features.md) | read | Retrieves features from DevCycle. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dynatrace Integration](actions/get-dynatrace-integration.md) | read | Retrieves Dynatrace integrations from DevCycle. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [List Linked Jira Issues](actions/list-linked-jira-issues.md) | read | Retrieves linked Jira issues for a feature from DevCycle. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metric](actions/get-metric.md) | read | Retrieves a metric from DevCycle. |
| [List Metric Associations](actions/list-metric-associations.md) | read | Retrieves metric associations from DevCycle. |
| [List Metrics](actions/list-metrics.md) | read | Retrieves metrics from DevCycle. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from DevCycle. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from DevCycle. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature Staleness](actions/get-feature-staleness.md) | read | Retrieves staleness details for a feature from DevCycle. |
| [Get Feature Total Evaluations](actions/get-feature-total-evaluations.md) | read | Retrieves total feature evaluations from DevCycle. |
| [Get Metric Results](actions/get-metric-results.md) | read | Retrieves results for a metric from DevCycle. |
| [Get Project Evaluations](actions/get-project-evaluations.md) | read | Retrieves project evaluations from DevCycle. |
| [Get Project Total Evaluations](actions/get-project-total-evaluations.md) | read | Retrieves total project evaluations from DevCycle. |
| [Get Test Metric Results](actions/get-test-metric-results.md) | read | Retrieves test metric results from DevCycle. |
| [List Project Stale Features](actions/list-project-stale-features.md) | read | Retrieves stale features for a project from DevCycle. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from DevCycle. |

