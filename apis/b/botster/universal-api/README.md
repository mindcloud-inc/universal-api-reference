# <img src="https://images.mindcloud.co/apps/icons/botster_1780330721082.png" alt="Botster logo" width="28" height="28"> Botster: Universal API

Run Botster bots and manage scraping jobs and results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/botster/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://botster.io
- **Vendor API docs:** https://botster.io/info/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botster/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read | Retrieves the available bots from Botster. |
| [Search Bots](actions/search-bots.md) | read | Finds bots in Botster by search query. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves your remaining Botster credits balance. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Job](actions/archive-job.md) | update | Archives an existing job in Botster. |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing job from Botster. |
| [Get Job](actions/get-job.md) | read | Retrieves a Botster job and its runs. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves the jobs in your Botster account. |
| [Restart Job](actions/restart-job.md) | update | Restarts an existing job in Botster. |
| [Run Bulk DNS Lookup](actions/run-bulk-dns-lookup.md) | create | Creates a Botster bulk DNS lookup job. |
| [Run Bulk Whois Lookup](actions/run-bulk-whois-lookup.md) | create | Creates a Botster bulk WHOIS lookup job. |
| [Run Company Website Finder](actions/run-company-website-finder.md) | create | Creates a Botster company website lookup job. |
| [Run Contact Data Scraper](actions/run-contact-data-scraper.md) | create | Creates a Botster contact data extraction job. |
| [Run Find Subdomains](actions/run-find-subdomains.md) | create | Creates a Botster subdomain discovery job. |
| [Run Google Maps Places Scraper](actions/run-google-maps-places-scraper.md) | create | Creates a Botster Google Maps place extraction job. |
| [Run Google Maps Reviews Scraper](actions/run-google-maps-reviews-scraper.md) | create | Creates a Botster Google review extraction job. |
| [Run Google Pagespeed Bulk Checker](actions/run-google-pagespeed-bulk-checker.md) | create | Creates a Botster Google PageSpeed checking job. |
| [Run Google Rank Checker](actions/run-google-rank-checker.md) | create | Creates a Botster Google rank checking job. |
| [Run Google Search Scraper](actions/run-google-search-scraper.md) | create | Creates a Botster Google search results extraction job. |
| [Run Google Search Suggestions Scraper](actions/run-google-search-suggestions-scraper.md) | create | Creates a Botster Google search suggestions job. |
| [Run LinkedIn Company Finder](actions/run-linked-in-company-finder.md) | create | Creates a Botster LinkedIn company lookup job. |
| [Run LinkedIn Profile to URL Finder](actions/run-linked-in-profile-to-url-finder.md) | create | Creates a Botster LinkedIn profile website lookup job. |
| [Run Search Volume and CPC Finder](actions/run-search-volume-and-cpc-finder.md) | create | Creates a Botster keyword search volume and CPC job. |
| [Run TikTok Profile Extractor](actions/run-tik-tok-profile-extractor.md) | create | Creates a Botster TikTok profile extraction job. |
| [Run Website Traffic Checker](actions/run-website-traffic-checker.md) | create | Creates a Botster website traffic estimate job. |
| [Run YouTube Search Scraper](actions/run-you-tube-search-scraper.md) | create | Creates a Botster YouTube search extraction job. |
| [Unarchive Job](actions/unarchive-job.md) | update | Unarchives an existing job in Botster. |

### Run

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Run](actions/delete-run.md) | delete | Deletes an existing run from Botster. |
| [Get Run](actions/get-run.md) | read | Retrieves result data for a Botster run. |

