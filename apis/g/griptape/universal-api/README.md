# <img src="https://images.mindcloud.co/apps/icons/griptape_1774968397408.png" alt="Griptape logo" width="28" height="28"> Griptape: Universal API

Operate Griptape Cloud resources including threads, rulesets, assistants, structures, tools, knowledge bases, data sources, and bucket assets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/griptape/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.griptape.ai/
- **Vendor API docs:** https://docs.griptape.ai/stable/griptape-cloud/api/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Threads](actions/list-threads.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/griptape/actions/list-threads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Run Tool Activity](actions/run-tool-activity.md) | create | Runs a tool activity in Griptape. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bucket Asset URL](actions/get-bucket-asset-url.md) | read | Retrieves a signed bucket asset URL from Griptape. |
| [List Bucket Assets](actions/list-bucket-assets.md) | read | Finds assets in a Griptape bucket. |
| [Save Bucket Asset](actions/save-bucket-asset.md) | update | Creates a bucket asset record in Griptape. |

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Run Assistant](actions/run-assistant.md) | create | Runs an assistant in Griptape. |

### Bucket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bucket](actions/get-bucket.md) | read | Retrieves a bucket from Griptape. |
| [List Buckets](actions/list-buckets.md) | read | Finds buckets in Griptape. |

### Data

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Sources](actions/list-data-sources.md) | read | Finds data sources in Griptape. |
| [Refresh Data Source](actions/refresh-data-source.md) | create | Creates a data source refresh job in Griptape. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Send Structure Run Event](actions/send-structure-run-event.md) | create | Sends a structure run event to Griptape. |
| [Stream Assistant Run Events](actions/stream-assistant-run-events.md) | read | Streams assistant run events from Griptape. |

### Knowledge

| Action | Operation | Description |
| --- | --- | --- |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read | Finds knowledge bases in Griptape. |
| [Query Knowledge Base](actions/query-knowledge-base.md) | read | Queries a knowledge base in Griptape. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Thread Messages](actions/list-thread-messages.md) | read | Finds messages in a Griptape thread. |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Rules In Ruleset](actions/list-rules-in-ruleset.md) | read | Finds rules in a Griptape ruleset. |

### Ruleset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ruleset](actions/get-ruleset.md) | read | Retrieves a ruleset from Griptape. |
| [List Rulesets](actions/list-rulesets.md) | read | Finds rulesets in Griptape. |

### Structure

| Action | Operation | Description |
| --- | --- | --- |
| [List Structures](actions/list-structures.md) | read | Finds structures in Griptape. |
| [Run Structure](actions/run-structure.md) | create | Runs a structure in Griptape. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread](actions/create-thread.md) | create | Creates a new thread in Griptape. |
| [Get Thread](actions/get-thread.md) | read | Retrieves a thread from Griptape. |
| [List Threads](actions/list-threads.md) | read | Finds threads in Griptape. |
| [Update Thread](actions/update-thread.md) | update | Updates an existing thread in Griptape. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tool OpenAPI](actions/get-tool-open-api.md) | read | Retrieves a tool OpenAPI schema from Griptape. |
| [List Tools](actions/list-tools.md) | read | Finds tools in Griptape. |

