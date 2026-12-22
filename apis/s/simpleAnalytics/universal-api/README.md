# <img src="https://images.mindcloud.co/apps/icons/simple-analytics_1776178497314.png" alt="Simple Analytics logo" width="28" height="28"> Simple Analytics: Universal API

Simple Analytics provides privacy-friendly website analytics APIs for aggregated stats, raw data exports, and account website administration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpleAnalytics/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://simpleanalytics.com
- **Vendor API docs:** https://docs.simpleanalytics.com/api/authenticate

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Websites](actions/list-websites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleAnalytics/actions/list-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Browser Names Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Browser Names Breakdown](actions/get-browser-names-breakdown.md) | read | Retrieves a browser breakdown from Simple Analytics. |

### Countries Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Countries Breakdown](actions/get-countries-breakdown.md) | read | Retrieves a country breakdown from Simple Analytics. |

### Data Point Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Data Points](actions/export-data-points.md) | read | Exports raw data points from Simple Analytics in JSON. |

### Data Point Export Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Export Data Points CSV](actions/export-data-points-csv.md) | read | Exports raw data points from Simple Analytics in CSV. |

### Device Types Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Types Breakdown](actions/get-device-types-breakdown.md) | read | Retrieves a device type breakdown from Simple Analytics. |

### Event Counts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Counts](actions/get-event-counts.md) | read | Retrieves specified event counts from Simple Analytics. |

### Filtered Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Filtered Stats](actions/get-filtered-stats.md) | read | Retrieves filtered stats from Simple Analytics. |

### Histogram

| Action | Operation | Description |
| --- | --- | --- |
| [Get Histogram](actions/get-histogram.md) | read | Retrieves histogram stats for a website in Simple Analytics. |

### Hourly Data Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Hourly Data JSON](actions/export-hourly-data-json.md) | read | Exports hourly data from Simple Analytics in JSON. |

### Hourly Data Export Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Export Hourly Data CSV](actions/export-hourly-data-csv.md) | read | Exports hourly data from Simple Analytics in CSV. |

### Os Names Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get OS Names Breakdown](actions/get-os-names-breakdown.md) | read | Retrieves an operating system breakdown from Simple Analytics. |

### Page Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Stats](actions/get-page-stats.md) | read | Retrieves stats for a specific page in Simple Analytics. |

### Pages Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pages Breakdown](actions/get-pages-breakdown.md) | read | Retrieves a page breakdown from Simple Analytics. |

### Referrers Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Referrers Breakdown](actions/get-referrers-breakdown.md) | read | Retrieves a referrer breakdown from Simple Analytics. |

### Seconds On Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Seconds On Page](actions/get-seconds-on-page.md) | read | Retrieves median seconds on page from Simple Analytics. |

### Utm Campaigns Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Campaigns Breakdown](actions/get-utm-campaigns-breakdown.md) | read | Retrieves a UTM campaign breakdown from Simple Analytics. |

### Utm Contents Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Contents Breakdown](actions/get-utm-contents-breakdown.md) | read | Retrieves a UTM content breakdown from Simple Analytics. |

### Utm Mediums Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Mediums Breakdown](actions/get-utm-mediums-breakdown.md) | read | Retrieves a UTM medium breakdown from Simple Analytics. |

### Utm Sources Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Sources Breakdown](actions/get-utm-sources-breakdown.md) | read | Retrieves a UTM source breakdown from Simple Analytics. |

### Utm Terms Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Terms Breakdown](actions/get-utm-terms-breakdown.md) | read | Retrieves a UTM term breakdown from Simple Analytics. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Add Website](actions/add-website.md) | create | Creates a new website in Simple Analytics. |
| [List Websites](actions/list-websites.md) | read | Retrieves websites from the authenticated Simple Analytics account. |

### Website Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Stats](actions/get-website-stats.md) | read | Retrieves aggregated website stats from Simple Analytics. |

