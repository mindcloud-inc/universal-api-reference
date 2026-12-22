# <img src="https://images.mindcloud.co/apps/icons/webcrawler-api_1774457140063.png" alt="Webcrawler API logo" width="28" height="28"> Webcrawler API: Universal API

Scrape websites, crawl pages, and monitor content changes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webcrawlerAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webcrawlerapi.com
- **Vendor API docs:** https://webcrawlerapi.com/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Feeds](actions/list-feeds.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/list-feeds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Api Status

| Action | Operation | Description |
| --- | --- | --- |
| [Ping API](actions/ping-api.md) | read | Retrieves API availability status from Webcrawler API. |

### Authentication Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Authentication](actions/check-authentication.md) | read | Retrieves authentication status from Webcrawler API. |

### Crawl Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Crawl Job](actions/cancel-crawl-job.md) | update | Cancels an existing crawl job in Webcrawler API. |
| [Create Crawl Job](actions/create-crawl-job.md) | create | Creates a website crawl job in Webcrawler API. |
| [Get Crawl Job](actions/get-crawl-job.md) | read | Retrieves crawl job status and results from Webcrawler API. |

### Crawl Job Url Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Crawl Job URLs](actions/get-crawl-job-urls.md) | read | Retrieves discovered URLs for a crawl job in Webcrawler API. |

### Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feed](actions/create-feed.md) | create | Creates a scheduled website monitoring feed in Webcrawler API. |
| [Delete Feed](actions/delete-feed.md) | delete | Deletes an existing feed from Webcrawler API. |
| [Force Run Feed](actions/force-run-feed.md) | update | Triggers an immediate feed run in Webcrawler API. |
| [Get Feed](actions/get-feed.md) | read | Retrieves feed details and recent runs from Webcrawler API. |
| [List Feeds](actions/list-feeds.md) | read | Retrieves all feeds for your organization from Webcrawler API. |
| [Pause Feed](actions/pause-feed.md) | update | Pauses an existing feed in Webcrawler API. |
| [Resume Feed](actions/resume-feed.md) | update | Resumes a paused feed in Webcrawler API. |

### Feed Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed JSON](actions/get-feed-json.md) | read | Retrieves feed changes in JSON Feed format from Webcrawler API. |

### Feed Rss

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed RSS](actions/get-feed-rss.md) | read | Retrieves feed changes in Atom format from Webcrawler API. |

### Organization Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Usage](actions/get-organization-usage.md) | read | Retrieves organization usage statistics from Webcrawler API. |

### Scrape Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scrape Job](actions/create-scrape-job.md) | create | Creates a single-page scrape job in Webcrawler API. |

### Scrape Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scrape Job](actions/get-scrape-job.md) | read | Retrieves scrape job status and results from Webcrawler API. |

### Webhook Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Resend Crawl Job Webhook](actions/resend-crawl-job-webhook.md) | update | Resends a crawl job webhook from Webcrawler API. |
| [Resend Feed Webhook](actions/resend-feed-webhook.md) | update | Resends a feed webhook from Webcrawler API. |

