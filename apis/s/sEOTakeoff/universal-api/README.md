# <img src="https://images.mindcloud.co/apps/icons/s-eotakeoff_1777305254504.png" alt="SEOTakeoff logo" width="28" height="28"> SEOTakeoff: Universal API

Find keywords, generate SEO articles, and publish content to your CMS

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sEOTakeoff/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.seotakeoff.com
- **Vendor API docs:** https://api.seotakeoff.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Jobs](actions/list-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/list-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tenantId": "string"
  }
}'
```

## Actions (20)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Articles](actions/list-articles.md) | read |  |
| [Queue Article](actions/queue-article.md) | create |  |
| [Search Articles](actions/search-articles.md) | read |  |

### Article Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Schedule Article](actions/schedule-article.md) | update |  |

### Autocomplete Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Suggestions](actions/autocomplete-suggestions.md) | read |  |

### Backlink Network Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Backlink Network Stats](actions/get-backlink-network-stats.md) | read |  |

### Cluster

| Action | Operation | Description |
| --- | --- | --- |
| [List Clusters](actions/list-clusters.md) | read |  |
| [List Clusters Dropdown](actions/list-clusters-dropdown.md) | read |  |
| [Search Clusters](actions/search-clusters.md) | read |  |

### Cluster Research

| Action | Operation | Description |
| --- | --- | --- |
| [Research Keywords](actions/research-keywords.md) | create |  |

### Generation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Generation Job](actions/create-generation-job.md) | create |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Jobs](actions/list-jobs.md) | read |  |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [List Keywords](actions/list-keywords.md) | read |  |

### Link Check Result

| Action | Operation | Description |
| --- | --- | --- |
| [Check Links](actions/check-links.md) | read |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read |  |

### Quality Score

| Action | Operation | Description |
| --- | --- | --- |
| [Score Article Quality](actions/score-article-quality.md) | read |  |

### Queued Article Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Schedule Queued Article](actions/schedule-queued-article.md) | update |  |

### Ranking Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Ranking Snapshot](actions/trigger-ranking-snapshot.md) | create |  |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [List Websites](actions/list-websites.md) | read |  |
| [Search Websites](actions/search-websites.md) | read |  |

