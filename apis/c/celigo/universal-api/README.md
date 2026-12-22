# <img src="https://images.mindcloud.co/apps/icons/image-2892_1795548521437.png" alt="Celigo logo" width="28" height="28"> Celigo: Universal API

Celigo: Monitor, run, and troubleshoot integration flows, jobs, and errors

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/celigo/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.celigo.com
- **Vendor API docs:** https://developer.celigo.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Token Info](actions/get-token-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Logs](actions/list-audit-logs.md) | read |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection](actions/get-connection.md) | read |  |
| [List Connections](actions/list-connections.md) | read |  |

### Connection Test

| Action | Operation | Description |
| --- | --- | --- |
| [Ping Connection](actions/ping-connection.md) | update |  |

### Execution Log Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Flow Run Execution Logs](actions/list-flow-run-execution-logs.md) | read |  |

### Export

| Action | Operation | Description |
| --- | --- | --- |
| [List Exports](actions/list-exports.md) | read |  |

### Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flow](actions/get-flow.md) | read |  |
| [List Flows](actions/list-flows.md) | read |  |

### Flow Error Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flow Error Summary](actions/get-flow-error-summary.md) | read |  |

### Flow Step Error

| Action | Operation | Description |
| --- | --- | --- |
| [List Open Errors](actions/list-open-errors.md) | read |  |
| [List Resolved Errors](actions/list-resolved-errors.md) | read |  |

### Import

| Action | Operation | Description |
| --- | --- | --- |
| [List Imports](actions/list-imports.md) | read |  |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration](actions/get-integration.md) | read |  |
| [List Integrations](actions/list-integrations.md) | read |  |

### Integration Error Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Error Summary](actions/get-integration-error-summary.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Job](actions/cancel-job.md) | update |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [List Latest Flow Jobs](actions/list-latest-flow-jobs.md) | read |  |

### Job Family

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Family](actions/get-job-family.md) | read |  |

### Token Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Info](actions/get-token-info.md) | read |  |

