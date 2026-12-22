# <img src="https://images.mindcloud.co/apps/icons/vector_1783535057491.png" alt="Ahrefs logo" width="28" height="28"> Ahrefs: Universal API

Access Ahrefs API v3 SEO, backlink, keyword, SERP, batch analysis, and subscription data from an Ahrefs workspace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ahrefs/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ahrefs.com
- **Vendor API docs:** https://docs.ahrefs.com/en/api/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Limits And Usage](actions/get-limits-and-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-limits-and-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyword Volume History](actions/get-keyword-volume-history.md) | read |  |
| [Get Keywords Overview](actions/get-keywords-overview.md) | read |  |
| [List Matching Terms](actions/list-matching-terms.md) | read |  |
| [List Organic Keywords](actions/list-organic-keywords.md) | read |  |
| [List Related Terms](actions/list-related-terms.md) | read |  |
| [List Search Suggestions](actions/list-search-suggestions.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Backlinks Stats](actions/get-backlinks-stats.md) | read |  |
| [Get Domain Rating](actions/get-domain-rating.md) | read |  |
| [Get Metrics History](actions/get-metrics-history.md) | read |  |
| [Get Public Domain Rating](actions/get-public-domain-rating.md) | read |  |
| [Get Refdomains History](actions/get-refdomains-history.md) | read |  |
| [Get SERP Overview](actions/get-serp-overview.md) | read |  |
| [Get Site Metrics](actions/get-site-metrics.md) | read |  |
| [List Anchors](actions/list-anchors.md) | read |  |
| [List Backlinks](actions/list-backlinks.md) | read |  |
| [List Linked Domains](actions/list-linked-domains.md) | read |  |
| [List Metrics By Country](actions/list-metrics-by-country.md) | read |  |
| [List Organic Competitors](actions/list-organic-competitors.md) | read |  |
| [List Pages By Backlinks](actions/list-pages-by-backlinks.md) | read |  |
| [List Paid Pages](actions/list-paid-pages.md) | read |  |
| [List Referring Domains](actions/list-referring-domains.md) | read |  |
| [List Top Pages](actions/list-top-pages.md) | read |  |
| [Run Batch Analysis](actions/run-batch-analysis.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Limits And Usage](actions/get-limits-and-usage.md) | read |  |

