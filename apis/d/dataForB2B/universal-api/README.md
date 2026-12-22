# <img src="https://images.mindcloud.co/apps/icons/dataforb2b-icon_1775758795234.png" alt="DataForB2B logo" width="28" height="28"> DataForB2B: Universal API

Access DataForB2B's real-time company, people, enrichment, typeahead, webhook, and account APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataForB2B/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dataforb2b.ai
- **Vendor API docs:** https://docs.dataforb2b.ai/get-started/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from DataForB2B. |

### Agentic Search

| Action | Operation | Description |
| --- | --- | --- |
| [Agentic Search](actions/agentic-search.md) | read | Searches DataForB2B with a prompt. |

### Category Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Categories Typeahead](actions/categories-typeahead.md) | read | Retrieves category suggestions from DataForB2B. |

### Company Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read | Searches for companies in DataForB2B. |

### Company Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Companies Typeahead](actions/companies-typeahead.md) | read | Retrieves company suggestions from DataForB2B. |

### Enriched Company

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company](actions/enrich-company.md) | read | Retrieves enriched company data from DataForB2B. |

### Enriched Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Profile](actions/enrich-profile.md) | read | Retrieves enriched profile data from DataForB2B. |

### Filter Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Text To Filters](actions/text-to-filters.md) | read | Converts text into DataForB2B search filters. |

### Industry Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Industries Typeahead](actions/industries-typeahead.md) | read | Retrieves industry suggestions from DataForB2B. |

### Location Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Locations Typeahead](actions/locations-typeahead.md) | read | Retrieves location suggestions from DataForB2B. |

### Monitored Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Add Profiles To Monitor](actions/add-profiles-to-monitor.md) | update | Adds profiles to monitoring in DataForB2B. |
| [Remove Profiles From Monitoring](actions/remove-profiles-from-monitoring.md) | delete | Removes profiles from monitoring in DataForB2B. |

### Person Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search People](actions/search-people.md) | read | Searches for people in DataForB2B. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read | Retrieves webhook events from DataForB2B. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in DataForB2B. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from DataForB2B. |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read | Retrieves a webhook subscription from DataForB2B. |

