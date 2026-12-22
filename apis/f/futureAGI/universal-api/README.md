# <img src="https://images.mindcloud.co/apps/icons/futureagi-icon-padded_1775675334142.png" alt="FutureAGI logo" width="28" height="28"> FutureAGI: Universal API

FutureAGI is an AI lifecycle platform for simulation, evaluation, observability, optimization, datasets, annotations, and guardrails for agentic applications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/futureAGI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.futureagi.com
- **Vendor API docs:** https://docs.futureagi.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agent Definitions](actions/list-agent-definitions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/futureAGI/actions/list-agent-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Export Queue](actions/export-queue.md) | read |  |
| [Find Queues For Source](actions/find-queues-for-source.md) | read |  |
| [Get Agent Definition](actions/get-agent-definition.md) | read |  |
| [Get Agent Version](actions/get-agent-version.md) | read |  |
| [Get Annotate Detail](actions/get-annotate-detail.md) | read |  |
| [Get Custom Eval Config](actions/get-custom-eval-config.md) | read |  |
| [Get Eval Log Details](actions/get-eval-log-details.md) | read |  |
| [Get Item Annotations](actions/get-item-annotations.md) | read |  |
| [Get Label](actions/get-label.md) | read |  |
| [Get Next Queue Item](actions/get-next-queue-item.md) | read |  |
| [Get Queue](actions/get-queue.md) | read |  |
| [Get Queue Agreement](actions/get-queue-agreement.md) | read |  |
| [Get Queue Analytics](actions/get-queue-analytics.md) | read |  |
| [Get Queue Progress](actions/get-queue-progress.md) | read |  |
| [Get Scenario Details](actions/get-scenario-details.md) | read |  |
| [Get Scores For Source](actions/get-scores-for-source.md) | read |  |
| [Get Simulation Analytics](actions/get-simulation-analytics.md) | read |  |
| [Get Simulation Metrics](actions/get-simulation-metrics.md) | read |  |
| [Get Simulation Runs](actions/get-simulation-runs.md) | read |  |
| [Get Version Call Executions](actions/get-version-call-executions.md) | read |  |
| [Get Version Eval Summary](actions/get-version-eval-summary.md) | read |  |
| [Health Check](actions/health-check.md) | read |  |
| [List Agent Definitions](actions/list-agent-definitions.md) | read |  |
| [List Agent Definitions](actions/list-agent-definitions2.md) | read |  |
| [List Agent Versions](actions/list-agent-versions.md) | read |  |
| [List Custom Eval Configs](actions/list-custom-eval-configs.md) | read |  |
| [List Eval Tasks](actions/list-eval-tasks.md) | read |  |
| [List Labels](actions/list-labels.md) | read |  |
| [List Queue Items](actions/list-queue-items.md) | read |  |
| [List Queues](actions/list-queues.md) | read |  |
| [List Scenarios](actions/list-scenarios.md) | read |  |
| [List Scores](actions/list-scores.md) | read |  |

