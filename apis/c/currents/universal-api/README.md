# <img src="https://images.mindcloud.co/apps/icons/images-9_1775771337080.png" alt="Currents logo" width="28" height="28"> Currents: Universal API

Currents API wrapper for test observability, runs, instances, spec files, test results, and Currents Actions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/currents/latest
- **Category:** IT Operations / Observability
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://currents.dev/
- **Vendor API docs:** https://docs.currents.dev/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currents/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action](actions/get-action.md) | read |  |
| [List Actions](actions/list-actions.md) | read |  |
| [List Active Actions](actions/list-active-actions.md) | read |  |
| [List Disabled Actions](actions/list-disabled-actions.md) | read |  |
| [Search Actions](actions/search-actions.md) | read |  |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instance](actions/get-instance.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Failing Spec Files](actions/list-failing-spec-files.md) | read |  |
| [List Slow Spec Files](actions/list-slow-spec-files.md) | read |  |
| [List Spec Files](actions/list-spec-files.md) | read |  |
| [Search Spec Files](actions/search-spec-files.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [Get Project Insights](actions/get-project-insights.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Test Signature](actions/generate-test-signature.md) | create |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Affected Test Executions](actions/get-affected-test-executions.md) | read |  |
| [Get Test Results](actions/get-test-results.md) | read |  |
| [List Action Executions](actions/list-action-executions.md) | read |  |
| [List Action Tests](actions/list-action-tests.md) | read |  |
| [List Affected Tests](actions/list-affected-tests.md) | read |  |
| [List Failing Tests](actions/list-failing-tests.md) | read |  |
| [List Flaky Tests](actions/list-flaky-tests.md) | read |  |
| [List Quarantined Tests](actions/list-quarantined-tests.md) | read |  |
| [List Skipped Tests](actions/list-skipped-tests.md) | read |  |
| [List Slow Tests](actions/list-slow-tests.md) | read |  |
| [List Tagged Tests](actions/list-tagged-tests.md) | read |  |
| [List Tests](actions/list-tests.md) | read |  |
| [Search Affected Tests](actions/search-affected-tests.md) | read |  |
| [Search Tests](actions/search-tests.md) | read |  |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Run](actions/get-run.md) | read |  |
| [List Runs](actions/list-runs.md) | read |  |

