# <img src="https://images.mindcloud.co/apps/icons/parallel-web-systems_1775734529238.png" alt="Parallel Web Systems logo" width="28" height="28"> Parallel Web Systems: Universal API

Parallel Web Systems provides AI-powered web search, extraction, task execution, FindAll enrichment workflows, chat completions, and monitor automation through the Parallel API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/parallelWebSystems/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://parallel.ai
- **Vendor API docs:** https://docs.parallel.ai/getting-started/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Monitors](actions/list-monitors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parallelWebSystems/actions/list-monitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Chat Completions](actions/chat-completions.md) | create |  |

### Event Group

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Event Group](actions/retrieve-event-group.md) | read |  |

### Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract](actions/extract.md) | create |  |

### Findall Event

| Action | Operation | Description |
| --- | --- | --- |
| [Stream FindAll Events](actions/stream-find-all-events.md) | read |  |

### Findall Run

| Action | Operation | Description |
| --- | --- | --- |
| [Add Enrichment to FindAll Run](actions/add-enrichment-to-find-all-run.md) | update |  |
| [Cancel FindAll Run](actions/cancel-find-all-run.md) | update |  |
| [Create FindAll Run](actions/create-find-all-run.md) | create |  |
| [Extend FindAll Run](actions/extend-find-all-run.md) | update |  |
| [Ingest FindAll Run](actions/ingest-find-all-run.md) | create |  |
| [Retrieve FindAll Run Status](actions/retrieve-find-all-run-status.md) | read |  |

### Findall Run Result

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve FindAll Run Result](actions/retrieve-find-all-run-result.md) | read |  |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create |  |
| [Delete Monitor](actions/delete-monitor.md) | delete |  |
| [List Monitors](actions/list-monitors.md) | read |  |
| [List Monitors By Cursor](actions/list-monitors-by-cursor.md) | read |  |
| [Retrieve Monitor](actions/retrieve-monitor.md) | read |  |
| [Update Monitor](actions/update-monitor.md) | update |  |

### Monitor Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitor Events](actions/list-monitor-events.md) | read |  |
| [Simulate Monitor Event](actions/simulate-monitor-event.md) | create |  |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get FindAll Run Schema](actions/get-find-all-run-schema.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | create |  |

### Task Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Runs to Task Group](actions/add-runs-to-task-group.md) | update |  |
| [Create Task Group](actions/create-task-group.md) | create |  |
| [Retrieve Task Group](actions/retrieve-task-group.md) | read |  |

### Task Group Event

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Task Group Events](actions/stream-task-group-events.md) | read |  |

### Task Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Run](actions/create-task-run.md) | create |  |
| [Fetch Task Group Runs](actions/fetch-task-group-runs.md) | read |  |
| [Retrieve Task Group Run](actions/retrieve-task-group-run.md) | read |  |
| [Retrieve Task Run](actions/retrieve-task-run.md) | read |  |

### Task Run Event

| Action | Operation | Description |
| --- | --- | --- |
| [Stream Task Run Events](actions/stream-task-run-events.md) | read |  |
| [Stream Task Run Events Beta](actions/stream-task-run-events-beta.md) | read |  |

### Task Run Input

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Task Run Input](actions/retrieve-task-run-input.md) | read |  |

### Task Run Result

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Task Run Result](actions/retrieve-task-run-result.md) | read |  |

