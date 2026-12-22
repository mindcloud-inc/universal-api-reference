# <img src="https://images.mindcloud.co/apps/icons/se-ranking_1772139302613.png" alt="SE Ranking Data logo" width="28" height="28"> SE Ranking Data: Universal API

Analyze keywords, backlinks, audits, and SEO data at scale.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/seRanking/latest
- **Category:** Marketing
- **Actions:** 60
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seranking.com
- **Vendor API docs:** https://seranking.com/api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Subscription Details](actions/get-subscription-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seRanking/actions/get-subscription-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (60)

### Ai Search

| Action | Operation | Description |
| --- | --- | --- |
| [Discover brand by URL](actions/discover-brand-by-url.md) | read | Discovers a brand by URL in SE Ranking Data. |
| [Get AI search leaderboard](actions/get-ai-search-leaderboard.md) | read | Retrieves the AI search leaderboard from SE Ranking Data. |
| [Get AI search overview](actions/get-ai-search-overview.md) | read | Retrieves AI search overview data from SE Ranking Data. |
| [Get prompts by brand](actions/get-prompts-by-brand.md) | read | Retrieves prompts by brand from SE Ranking Data. |
| [Get prompts by target](actions/get-prompts-by-target.md) | read | Retrieves prompts by target from SE Ranking Data. |

### Backlink

| Action | Operation | Description |
| --- | --- | --- |
| [Export backlinks data](actions/export-backlinks-data.md) | read | Exports backlink data from SE Ranking Data. |
| [Fetch backlinks in batches](actions/fetch-backlinks-in-batches.md) | read | Retrieves backlinks in batches from SE Ranking Data. |
| [Get backlink anchor texts](actions/get-backlink-anchor-texts.md) | read | Retrieves backlink anchor texts from SE Ranking Data. |
| [Get backlink metrics](actions/get-backlink-metrics.md) | read | Retrieves backlink metrics from SE Ranking Data. |
| [Get backlink summary](actions/get-backlink-summary.md) | read | Retrieves a backlink summary from SE Ranking Data. |
| [Get cumulative backlinks over time](actions/get-cumulative-backlinks-over-time.md) | read | Retrieves cumulative backlinks over time from SE Ranking Data. |
| [Get daily count of new and lost backlinks](actions/get-daily-count-of-new-and-lost-backlinks.md) | read | Retrieves daily new and lost backlink counts from SE Ranking Data. |
| [Get daily count of new and lost referring domains](actions/get-daily-count-of-new-and-lost-referring-domains.md) | read | Retrieves daily new and lost referring domain counts from SE Ranking Data. |
| [Get domain authority](actions/get-domain-authority.md) | read | Retrieves domain authority from SE Ranking Data. |
| [Get domain authority distribution](actions/get-domain-authority-distribution.md) | read | Retrieves domain authority distribution from SE Ranking Data. |
| [Get domain authority history](actions/get-domain-authority-history.md) | read | Retrieves domain authority history from SE Ranking Data. |
| [Get page and domain authority](actions/get-page-and-domain-authority.md) | read | Retrieves page and domain authority from SE Ranking Data. |
| [Get page authority](actions/get-page-authority.md) | read | Retrieves page authority from SE Ranking Data. |
| [Get page authority history](actions/get-page-authority-history.md) | read | Retrieves page authority history from SE Ranking Data. |
| [Get total backlinks count](actions/get-total-backlinks-count.md) | read | Retrieves the total backlinks count from SE Ranking Data. |
| [Get total referring domains count](actions/get-total-referring-domains-count.md) | read | Retrieves the total referring domains count from SE Ranking Data. |
| [Get total referring IPs count](actions/get-total-referring-ips-count.md) | read | Retrieves the total referring IPs count from SE Ranking Data. |
| [Get total referring subnets count](actions/get-total-referring-subnets-count.md) | read | Retrieves the total referring subnets count from SE Ranking Data. |
| [List all backlinks](actions/list-all-backlinks.md) | read | Retrieves all backlinks from SE Ranking Data. |
| [List indexed pages with backlinks](actions/list-indexed-pages-with-backlinks.md) | read | Retrieves indexed pages with backlinks from SE Ranking Data. |
| [List new and lost backlinks](actions/list-new-and-lost-backlinks.md) | read | Retrieves new and lost backlinks from SE Ranking Data. |
| [List new and lost referring domains](actions/list-new-and-lost-referring-domains.md) | read | Retrieves new and lost referring domains from SE Ranking Data. |
| [List referring domains](actions/list-referring-domains.md) | read | Retrieves referring domains from SE Ranking Data. |
| [List referring IPs](actions/list-referring-ips.md) | read | Retrieves referring IPs from SE Ranking Data. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze keyword overlap and gaps](actions/analyze-keyword-overlap-and-gaps.md) | read | Analyzes keyword overlap and gaps in SE Ranking Data. |
| [Get domain competitors](actions/get-domain-competitors.md) | read | Retrieves domain competitors from SE Ranking Data. |
| [Get domain pages](actions/get-domain-pages.md) | read | Retrieves domain pages from SE Ranking Data. |
| [Get domain subdomains](actions/get-domain-subdomains.md) | read | Retrieves domain subdomains from SE Ranking Data. |
| [Get domain traffic and keyword history](actions/get-domain-traffic-and-keyword-history.md) | read | Retrieves domain traffic and keyword history from SE Ranking Data. |
| [Get paid ads by keyword](actions/get-paid-ads-by-keyword.md) | read | Retrieves paid ads by keyword from SE Ranking Data. |
| [Get paid ads for domain](actions/get-paid-ads-for-domain.md) | read | Retrieves paid ads for a domain from SE Ranking Data. |
| [Get worldwide URL overview](actions/get-worldwide-url-overview.md) | read | Retrieves a worldwide URL overview from SE Ranking Data. |

### Domain Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Keyword Rankings](actions/get-domain-keyword-rankings.md) | read | Retrieves domain keyword rankings from SE Ranking Data. |

### Domain Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Overview by Region](actions/get-domain-overview-by-region.md) | read | Retrieves a regional domain overview from SE Ranking Data. |
| [Get Worldwide Domain Overview](actions/get-worldwide-domain-overview.md) | read | Retrieves a worldwide domain overview from SE Ranking Data. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [Export keyword metrics](actions/export-keyword-metrics.md) | read | Exports keyword metrics from SE Ranking Data. |
| [Get longtail keywords](actions/get-longtail-keywords.md) | read | Retrieves longtail keywords from SE Ranking Data. |
| [Get question keywords](actions/get-question-keywords.md) | read | Retrieves question keywords from SE Ranking Data. |
| [Get related keywords](actions/get-related-keywords.md) | read | Retrieves related keywords from SE Ranking Data. |
| [Get similar keywords](actions/get-similar-keywords.md) | read | Retrieves similar keywords from SE Ranking Data. |

### Site Audit

| Action | Operation | Description |
| --- | --- | --- |
| [Create advanced audit](actions/create-advanced-audit.md) | create | Creates an advanced website audit in SE Ranking Data. |
| [Create standard audit](actions/create-standard-audit.md) | create | Creates a standard website audit in SE Ranking Data. |
| [Delete audit](actions/delete-audit.md) | delete | Deletes an audit from SE Ranking Data. |
| [Get all crawled pages](actions/get-all-crawled-pages.md) | read | Retrieves all crawled pages from SE Ranking Data. |
| [Get all found links](actions/get-all-found-links.md) | read | Retrieves all found links from SE Ranking Data. |
| [Get all issues by URL](actions/get-all-issues-by-url.md) | read | Retrieves all issues by URL from SE Ranking Data. |
| [Get audit history by date](actions/get-audit-history-by-date.md) | read | Retrieves audit history by date from SE Ranking Data. |
| [Get audit pages by issue](actions/get-audit-pages-by-issue.md) | read | Retrieves audit pages by issue from SE Ranking Data. |
| [Get audit report](actions/get-audit-report.md) | read | Retrieves an audit report from SE Ranking Data. |
| [Get audit status](actions/get-audit-status.md) | read | Retrieves audit status from SE Ranking Data. |
| [List audits](actions/list-audits.md) | read | Retrieves a list of audits from SE Ranking Data. |
| [Recheck advanced audit](actions/recheck-advanced-audit.md) | update | Rechecks an advanced audit in SE Ranking Data. |
| [Recheck standard audit](actions/recheck-standard-audit.md) | update | Rechecks a standard audit in SE Ranking Data. |
| [Update audit title](actions/update-audit-title.md) | update | Updates an audit title in SE Ranking Data. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Details](actions/get-subscription-details.md) | read | Retrieves subscription details from SE Ranking Data. |

