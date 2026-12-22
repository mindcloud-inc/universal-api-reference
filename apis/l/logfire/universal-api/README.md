# <img src="https://images.mindcloud.co/apps/icons/logo-logfire-sistemas-prevencao-incendios-160px_1776193410776.png" alt="Logfire logo" width="28" height="28"> Logfire: Universal API

Query Pydantic Logfire project data with SQL through the Logfire Query API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logfire/latest
- **Category:** IT Operations / Observability
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pydantic.dev/logfire
- **Vendor API docs:** https://pydantic.dev/docs/logfire/manage/query-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Run Query](actions/run-query.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logfire/actions/run-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sql": "SELECT start_timestamp, message FROM records LIMIT 10"
  }
}'
```

## Actions (7)

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [List Metrics](actions/list-metrics.md) | read | Retrieves metrics from Logfire. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [List Exceptions](actions/list-exceptions.md) | read | Retrieves exceptions from Logfire. |
| [List Recent Logs](actions/list-recent-logs.md) | read | Retrieves recent logs from Logfire. |
| [List Recent Records](actions/list-recent-records.md) | read | Retrieves recent records from Logfire. |
| [List Recent Spans](actions/list-recent-spans.md) | read | Retrieves recent spans from Logfire. |
| [List Warnings And Errors](actions/list-warnings-and-errors.md) | read | Retrieves warnings and errors from Logfire. |
| [Run Query](actions/run-query.md) | read | Runs a query against Logfire data. |

