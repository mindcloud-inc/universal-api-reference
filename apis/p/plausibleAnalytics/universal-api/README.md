# <img src="https://images.mindcloud.co/apps/icons/plausible-analytics_1776954176426.png" alt="Plausible Analytics logo" width="28" height="28"> Plausible Analytics: Universal API

Plausible Analytics is a privacy-friendly web analytics platform for querying traffic metrics, managing sites, and sending events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/plausibleAnalytics/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://plausible.io
- **Vendor API docs:** https://plausible.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Api Health

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Health](actions/check-api-health.md) | read | Retrieves Plausible Analytics API health status. |

### Behavioral Filter Result

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Behavioral Filters](actions/apply-behavioral-filters.md) | read | Retrieves stats from Plausible Analytics using behavioral filters. |

### Browser Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Browser Breakdown](actions/get-browser-breakdown.md) | read | Retrieves browser breakdown metrics from Plausible Analytics. |

### Campaign Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Breakdown](actions/get-campaign-breakdown.md) | read | Retrieves campaign breakdown metrics from Plausible Analytics. |

### Case Insensitive Filter Result

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Case Insensitively](actions/filter-case-insensitively.md) | read | Retrieves filtered stats from Plausible Analytics using case-insensitive matching. |

### Channel Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Breakdown](actions/get-channel-breakdown.md) | read | Retrieves channel breakdown metrics from Plausible Analytics. |

### City Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get City Breakdown](actions/get-city-breakdown.md) | read | Retrieves city breakdown metrics from Plausible Analytics. |

### Country And City Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country and City Analysis](actions/get-country-and-city-analysis.md) | read | Retrieves country and city metrics from Plausible Analytics. |

### Custom Date Range Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Date Range Stats](actions/get-custom-date-range-stats.md) | read | Retrieves custom date range stats from Plausible Analytics. |

### Custom Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Property](actions/create-custom-property.md) | create | Creates a custom property in a Plausible Analytics site. |
| [Delete Custom Property](actions/delete-custom-property.md) | delete | Deletes a custom property from a Plausible Analytics site. |
| [List Custom Properties](actions/list-custom-properties.md) | read | Retrieves custom properties from a Plausible Analytics site. |

### Custom Property Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Query by Custom Properties](actions/query-by-custom-properties.md) | read | Retrieves stats from Plausible Analytics using custom properties. |

### Custom Property Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Property Breakdown](actions/get-custom-property-breakdown.md) | read | Retrieves custom property breakdown metrics from Plausible Analytics. |

### Device Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Breakdown](actions/get-device-breakdown.md) | read | Retrieves device breakdown metrics from Plausible Analytics. |

### Entry Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entry Pages](actions/get-entry-pages.md) | read | Retrieves entry pages from Plausible Analytics. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Send Event](actions/send-event.md) | create | Sends a pageview or custom event to Plausible Analytics. |

### Exit Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exit Pages](actions/get-exit-pages.md) | read | Retrieves exit pages from Plausible Analytics. |

### Filtered Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Filter by Page and Country](actions/filter-by-page-and-country.md) | read | Retrieves stats from Plausible Analytics filtered by page and country. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Goal](actions/delete-goal.md) | delete | Deletes an existing goal from a Plausible Analytics site. |
| [List Goals](actions/list-goals.md) | read | Retrieves goals from a Plausible Analytics site. |
| [Upsert Goal](actions/upsert-goal.md) | update | Finds or creates a goal in a Plausible Analytics site. |

### Goal Conversion Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Goal Conversions](actions/get-goal-conversions.md) | read | Retrieves goal conversion metrics from Plausible Analytics. |

### Guest

| Action | Operation | Description |
| --- | --- | --- |
| [List Guests](actions/list-guests.md) | read | Retrieves guest invitations and memberships from a Plausible Analytics site. |

### Guest Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Guest](actions/delete-guest.md) | delete | Deletes a guest invitation or membership from a Plausible Analytics site. |
| [Invite Guest](actions/invite-guest.md) | create | Creates a guest invitation in a Plausible Analytics site. |

### Hourly Time Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hourly Time Labels](actions/get-hourly-time-labels.md) | read | Retrieves hourly time-series metrics with labels from Plausible Analytics. |

### Imported Data Report

| Action | Operation | Description |
| --- | --- | --- |
| [Include Imported Data](actions/include-imported-data.md) | read | Retrieves stats from Plausible Analytics including imported data. |

### Landing Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Landing Pages](actions/get-landing-pages.md) | read | Retrieves landing pages from Plausible Analytics. |

### Operating System Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Operating System Breakdown](actions/get-operating-system-breakdown.md) | read | Retrieves operating system breakdown metrics from Plausible Analytics. |

### Paginated Stats Result

| Action | Operation | Description |
| --- | --- | --- |
| [Paginate Stats Results](actions/paginate-stats-results.md) | read | Retrieves paginated stats results from Plausible Analytics. |

### Realtime Visitors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Realtime Visitors](actions/get-realtime-visitors.md) | read | Retrieves real-time visitor counts from Plausible Analytics. |

### Referrer Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Referrer Breakdown](actions/get-referrer-breakdown.md) | read | Retrieves referrer breakdown metrics from Plausible Analytics. |

### Region Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Region Breakdown](actions/get-region-breakdown.md) | read | Retrieves region breakdown metrics from Plausible Analytics. |

### Revenue Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Revenue Metrics](actions/get-revenue-metrics.md) | read | Retrieves revenue metrics from Plausible Analytics. |

### Segment Filter Result

| Action | Operation | Description |
| --- | --- | --- |
| [Filter by Segment](actions/filter-by-segment.md) | read | Retrieves segment-filtered stats from Plausible Analytics. |

### Shared Link

| Action | Operation | Description |
| --- | --- | --- |
| [Upsert Shared Link](actions/upsert-shared-link.md) | update | Finds or creates a shared dashboard link in Plausible Analytics. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in Plausible Analytics. |
| [Delete Site](actions/delete-site.md) | delete | Deletes an existing site from Plausible Analytics. |
| [Get Site](actions/get-site.md) | read | Retrieves a site from Plausible Analytics by domain. |
| [List Sites](actions/list-sites.md) | read | Retrieves accessible sites from Plausible Analytics. |
| [Update Site](actions/update-site.md) | update | Updates an existing site in Plausible Analytics. |

### Stats Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query Stats](actions/query-stats.md) | read | Retrieves historical or real-time stats from Plausible Analytics. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves accessible teams from Plausible Analytics. |

### Time Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Series](actions/get-time-series.md) | read | Retrieves time-series metrics from Plausible Analytics. |

### Top Country

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Countries](actions/get-top-countries.md) | read | Retrieves top countries from Plausible Analytics. |

### Top Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Pages](actions/get-top-pages.md) | read | Retrieves top pages from Plausible Analytics. |

### Top Source

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Sources](actions/get-top-sources.md) | read | Retrieves top traffic sources from Plausible Analytics. |

### Traffic Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Traffic Summary](actions/get-traffic-summary.md) | read | Retrieves traffic summary metrics from Plausible Analytics. |

### Utm Source Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Source Analysis](actions/get-utm-source-analysis.md) | read | Retrieves UTM source and medium metrics from Plausible Analytics. |

