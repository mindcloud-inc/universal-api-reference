# <img src="https://images.mindcloud.co/apps/icons/valyu-network-logo_1777053056281.jpeg" alt="Valyu logo" width="28" height="28"> Valyu: Universal API

Search the web, extract content, answer questions, and run research

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/valyu/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.valyu.ai
- **Vendor API docs:** https://docs.valyu.ai/home

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Datasources](actions/list-datasources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/valyu/actions/list-datasources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Answer Query](actions/answer-query.md) | read |  |

### Content Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contents Job](actions/create-contents-job.md) | create |  |

### Content Result

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Contents](actions/extract-contents.md) | read |  |
| [Get Contents Job Status](actions/get-contents-job-status.md) | read |  |

### Datasource

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasources](actions/list-datasources.md) | read |  |

### Datasource Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasource Categories](actions/list-datasource-categories.md) | read |  |

### Deepresearch Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create DeepResearch Task](actions/create-deep-research-task.md) | create |  |
| [Get DeepResearch Task Status](actions/get-deep-research-task-status.md) | read |  |
| [List DeepResearch Tasks](actions/list-deep-research-tasks.md) | read |  |
| [Update DeepResearch Task](actions/update-deep-research-task.md) | update |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read |  |

