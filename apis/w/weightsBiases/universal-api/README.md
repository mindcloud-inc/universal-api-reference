# <img src="https://images.mindcloud.co/apps/icons/wab-logo_1778098132920.png" alt="Weights & Biases logo" width="28" height="28"> Weights & Biases: Universal API

Track, query, and manage W&B Weave traces, objects, tables, evaluations, feedback, and related project resources from the official Weave Service API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weightsBiases/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wandb.ai
- **Vendor API docs:** https://docs.wandb.ai/weave/reference/service-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Server Info](actions/get-server-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weightsBiases/actions/get-server-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [List Aliases](actions/list-aliases.md) | read | Retrieves aliases from Weights & Biases. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Query Calls](actions/query-calls.md) | read | Retrieves call records from Weights & Biases. |
| [Read Call](actions/read-call.md) | read | Retrieves a call record from Weights & Biases. |

### Call Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calls Count](actions/get-calls-count.md) | read | Retrieves call counts from Weights & Biases. |

### Call Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Stats](actions/get-call-stats.md) | read | Retrieves call statistics from Weights & Biases. |

### Call Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calls Usage](actions/get-calls-usage.md) | read | Retrieves call usage metrics from Weights & Biases. |

### Caller Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Caller Location](actions/get-caller-location.md) | read | Retrieves caller location details from Weights & Biases. |

### Cost

| Action | Operation | Description |
| --- | --- | --- |
| [Query Costs](actions/query-costs.md) | read | Retrieves cost records from Weights & Biases. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Query Feedback](actions/query-feedback.md) | read | Retrieves feedback records from Weights & Biases. |

### Feedback Payload Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feedback Payload Schema](actions/get-feedback-payload-schema.md) | read | Retrieves feedback payload schema from Weights & Biases. |

### Feedback Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feedback Stats](actions/get-feedback-stats.md) | read | Retrieves feedback statistics from Weights & Biases. |

### File Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Content](actions/get-file-content.md) | read | Retrieves file content from Weights & Biases. |

### Files Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Files Stats](actions/get-files-stats.md) | read | Retrieves file storage statistics from Weights & Biases. |

### Health Status

| Action | Operation | Description |
| --- | --- | --- |
| [Read Root](actions/read-root.md) | read | Retrieves root health status from Weights & Biases. |

### Object

| Action | Operation | Description |
| --- | --- | --- |
| [Query Objects](actions/query-objects.md) | read | Retrieves object versions from Weights & Biases. |
| [Read Object](actions/read-object.md) | read | Retrieves an object version from Weights & Biases. |

### Project Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Projects Info](actions/get-projects-info.md) | read | Retrieves project identifiers from Weights & Biases. |

### Reference

| Action | Operation | Description |
| --- | --- | --- |
| [Read Refs Batch](actions/read-refs-batch.md) | read | Retrieves refs in batch from Weights & Biases. |

### Server Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Server Info](actions/get-server-info.md) | read | Retrieves trace server information from Weights & Biases. |

### Table Row

| Action | Operation | Description |
| --- | --- | --- |
| [Query Table](actions/query-table.md) | read | Retrieves table rows from Weights & Biases. |

### Table Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Stats](actions/get-table-stats.md) | read | Retrieves table statistics from Weights & Biases. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Weights & Biases. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Query Threads](actions/query-threads.md) | read | Retrieves threads from Weights & Biases. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Read Version](actions/read-version.md) | read | Retrieves the trace service version from Weights & Biases. |

