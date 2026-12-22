# <img src="https://images.mindcloud.co/apps/icons/exa_1774455320114.png" alt="Exa logo" width="28" height="28"> Exa: Universal API

Exa: Search, research, and extract structured web data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/exa/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://exa.ai
- **Vendor API docs:** https://exa.ai/docs/reference/search-api-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search](actions/search.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (40)

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Answer](actions/answer.md) | read | Retrieves an answer from Exa. |

### Content Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contents](actions/get-contents.md) | read | Retrieves page contents from Exa. |

### Context Response

| Action | Operation | Description |
| --- | --- | --- |
| [Context](actions/context.md) | read | Retrieves context from Exa. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Exa. |
| [List Events](actions/list-events.md) | read | Retrieves events from Exa. |

### Import

| Action | Operation | Description |
| --- | --- | --- |
| [Create Import](actions/create-import.md) | create | Creates a new import in Exa. |
| [Get Import](actions/get-import.md) | read | Retrieves an import from Exa. |
| [List Imports](actions/list-imports.md) | read | Retrieves imports from Exa. |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create | Creates a new monitor in Exa. |
| [Delete Monitor](actions/delete-monitor.md) | delete | Deletes an existing monitor from Exa. |
| [Get Monitor](actions/get-monitor.md) | read | Retrieves a monitor from Exa. |
| [List Monitors](actions/list-monitors.md) | read | Retrieves monitors from Exa. |
| [Trigger Monitor Run](actions/trigger-monitor-run.md) | update | Triggers a monitor run in Exa. |
| [Update Monitor](actions/update-monitor.md) | update | Updates an existing monitor in Exa. |

### Monitor Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monitor Run](actions/get-monitor-run.md) | read | Retrieves a monitor run from Exa. |
| [List Monitor Runs](actions/list-monitor-runs.md) | read | Retrieves monitor runs from Exa. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds relevant search results in Exa. |

### Similar Link

| Action | Operation | Description |
| --- | --- | --- |
| [Find Similar Links](actions/find-similar-links.md) | read | Finds links similar to a URL in Exa. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Exa. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Exa. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Exa. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Exa. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Exa. |

### Webset

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Webset](actions/cancel-webset.md) | update | Cancels a running webset in Exa. |
| [Create Webset](actions/create-webset.md) | create | Creates a new webset in Exa. |
| [Delete Webset](actions/delete-webset.md) | delete | Deletes an existing webset from Exa. |
| [Get Webset](actions/get-webset.md) | read | Retrieves a webset from Exa. |
| [List Websets](actions/list-websets.md) | read | Retrieves websets from Exa. |
| [Update Webset](actions/update-webset.md) | update | Updates an existing webset in Exa. |

### Webset Enrichment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Webset Enrichment](actions/cancel-webset-enrichment.md) | update | Cancels a running webset enrichment in Exa. |
| [Create Webset Enrichment](actions/create-webset-enrichment.md) | create | Creates a new webset enrichment in Exa. |
| [Delete Webset Enrichment](actions/delete-webset-enrichment.md) | delete | Deletes an existing webset enrichment from Exa. |
| [Get Webset Enrichment](actions/get-webset-enrichment.md) | read | Retrieves a webset enrichment from Exa. |
| [Update Webset Enrichment](actions/update-webset-enrichment.md) | update | Updates an existing webset enrichment in Exa. |

### Webset Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webset Item](actions/get-webset-item.md) | read | Retrieves a webset item from Exa. |
| [List Webset Items](actions/list-webset-items.md) | read | Retrieves webset items from Exa. |

### Webset Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Webset](actions/preview-webset.md) | read | Retrieves a webset preview from Exa. |

### Webset Search

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Webset Search](actions/cancel-webset-search.md) | update | Cancels a running webset search in Exa. |
| [Create Webset Search](actions/create-webset-search.md) | create | Creates a new webset search in Exa. |
| [Get Webset Search](actions/get-webset-search.md) | read | Retrieves a webset search from Exa. |

