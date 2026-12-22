# <img src="https://images.mindcloud.co/apps/icons/prerender-icon_1776184107078.png" alt="Prerender.io logo" width="28" height="28"> Prerender.io: Universal API

Prerender.io is a search-engine rendering and cache-management platform for JavaScript-heavy websites, with APIs for environment settings, cached URLs, sitemaps, domains, SEO metrics, analytics, notifications, and related account operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/prerenderio/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 90
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://prerender.io
- **Vendor API docs:** https://docs.prerender.io/docs/6-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Environment](actions/get-v3-environment.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-environment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (90)

### Aggregated Metrics Cache Hit Miss Time

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Cache Hit Miss Time](actions/get-v4-aggregated-metrics-cache-hit-miss-time.md) | read | Retrieves cache hit-miss time metrics from Prerender.io. |

### Aggregated Metrics Cache Hits Ratio Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Cache Hits Ratio Summary](actions/get-v4-aggregated-metrics-cache-hits-ratio-summary.md) | read | Retrieves a cache hits ratio summary from Prerender.io. |

### Aggregated Metrics Crawlers

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Crawlers](actions/get-v4-aggregated-metrics-crawlers.md) | read | Retrieves crawler metrics from Prerender.io. |

### Aggregated Metrics Delivery Times

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Delivery Times](actions/get-v4-aggregated-metrics-delivery-times.md) | read | Retrieves delivery time metrics from Prerender.io. |

### Aggregated Metrics Delivery Times Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Delivery Times Summary](actions/get-v4-aggregated-metrics-delivery-times-summary.md) | read | Retrieves a delivery times summary from Prerender.io. |

### Aggregated Metrics Error Rate Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Error Rate Summary](actions/get-v4-aggregated-metrics-error-rate-summary.md) | read | Retrieves an error rate summary from Prerender.io. |

### Aggregated Metrics Page Delivered Daily

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Delivered Daily](actions/get-v3-aggregated-metrics-page-delivered-daily.md) | read | Retrieves daily delivered page metrics from Prerender.io. |

### Aggregated Metrics Page Delivered Status Code Daily

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Delivered Status Code Daily](actions/get-v3-aggregated-metrics-page-delivered-status-code-daily.md) | read | Retrieves daily delivered page status code metrics from Prerender.io. |

### Aggregated Metrics Page Delivered Status Code Overview

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Delivered Status Code Overview](actions/get-v3-aggregated-metrics-page-delivered-status-code-overview.md) | read | Retrieves an overview of delivered page status code metrics from Prerender.io. |

### Aggregated Metrics Page Delivered User Agent Daily

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Delivered User Agent Daily](actions/get-v3-aggregated-metrics-page-delivered-user-agent-daily.md) | read | Retrieves daily delivered page user agent metrics from Prerender.io. |

### Aggregated Metrics Page Delivered User Agent Overview

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Delivered User Agent Overview](actions/get-v3-aggregated-metrics-page-delivered-user-agent-overview.md) | read | Retrieves an overview of delivered page user agent metrics from Prerender.io. |

### Aggregated Metrics Page Rendered Status Code Daily

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Rendered Status Code Daily](actions/get-v3-aggregated-metrics-page-rendered-status-code-daily.md) | read | Retrieves daily rendered page status code metrics from Prerender.io. |

### Aggregated Metrics Page Rendered Status Code Overview

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Page Rendered Status Code Overview](actions/get-v3-aggregated-metrics-page-rendered-status-code-overview.md) | read | Retrieves an overview of rendered page status code metrics from Prerender.io. |

### Aggregated Metrics Pages Crawled

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Pages Crawled](actions/get-v4-aggregated-metrics-pages-crawled.md) | read | Retrieves pages crawled metrics from Prerender.io. |

### Aggregated Metrics Pages Crawled Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Pages Crawled Summary](actions/get-v4-aggregated-metrics-pages-crawled-summary.md) | read | Retrieves a pages crawled summary from Prerender.io. |

### Aggregated Metrics Pages Crawled Volume

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Pages Crawled Volume](actions/get-v4-aggregated-metrics-pages-crawled-volume.md) | read | Retrieves pages crawled volume metrics from Prerender.io. |

### Aggregated Metrics Pages Rendered

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Pages Rendered](actions/get-v4-aggregated-metrics-pages-rendered.md) | read | Retrieves pages rendered metrics from Prerender.io. |

### Aggregated Metrics Renders Daily

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Renders Daily](actions/get-v3-aggregated-metrics-renders-daily.md) | read | Retrieves daily render metrics from Prerender.io. |

### Aggregated Metrics Status Codes

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Status Codes](actions/get-v4-aggregated-metrics-status-codes.md) | read | Retrieves status code metrics from Prerender.io. |

### Aggregated Metrics Trial Overview

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Trial Overview](actions/get-v3-aggregated-metrics-trial-overview.md) | read | Retrieves a trial overview from Prerender.io. |

### Aggregated Metrics Usage Overview

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Metrics Usage Overview](actions/get-v3-aggregated-metrics-usage-overview.md) | read | Retrieves a usage overview from Prerender.io. |

### Ai Insights Diagnostics

| Action | Operation | Description |
| --- | --- | --- |
| [List Ai Insights Diagnostics](actions/get-v3-ai-insights-diagnostics.md) | read | Retrieves AI insights diagnostics from Prerender.io. |
| [Get Ai Insights Diagnostics](actions/get-v3-ai-insights-diagnostics-reportid.md) | read | Retrieves an AI insights diagnostics report from Prerender.io. |
| [Create Ai Insights Diagnostics](actions/post-v3-ai-insights-diagnostics.md) | create | Creates an AI insights diagnostics report in Prerender.io. |

### Analytics Crawled Pages

| Action | Operation | Description |
| --- | --- | --- |
| [List Analytics Crawled Pages](actions/get-v3-analytics-crawled-pages.md) | read | Retrieves analytics crawled pages from Prerender.io. |

### Analytics Crawled Pages Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Analytics Crawled Pages Export](actions/post-v3-analytics-crawled-pages-export.md) | create | Creates an analytics crawled pages export in Prerender.io. |

### Billing Estimation

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Estimation](actions/get-v3-billing-estimation.md) | read | Retrieves billing estimation from Prerender.io. |

### Billing Expense Monthly

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Expense Monthly](actions/get-v3-billing-expense-monthly.md) | read | Retrieves monthly billing expenses from Prerender.io. |

### Billing Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Invoices](actions/get-v3-billing-invoices.md) | read | Retrieves billing invoices from Prerender.io. |

### Billing Invoices Download Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Invoices Download Link](actions/get-v3-billing-invoices-id-download-link.md) | read | Retrieves an invoice download link from Prerender.io. |

### Billing Is Payment Info Valid

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Is Payment Info Valid](actions/get-v3-billing-is-payment-info-valid.md) | read | Retrieves payment info validation from Prerender.io. |

### Cdn Analytics Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cdn Analytics Export](actions/post-v3-cdn-analytics-export.md) | create | Creates a CDN analytics export in Prerender.io. |

### Cdn Requests Per Domain Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cdn Requests Per Domain Export](actions/post-v3-cdn-requests-per-domain-export.md) | create | Creates a CDN requests-per-domain export in Prerender.io. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [List Coupons](actions/get-v3-coupons.md) | read | Retrieves coupons from Prerender.io. |

### Coupons Apply

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupons Apply](actions/post-v3-coupons-apply-id.md) | create | Applies a coupon in Prerender.io. |

### Coupons Deactivate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupons Deactivate](actions/post-v3-coupons-deactivate-id.md) | create | Deactivates a coupon in Prerender.io. |

### Domain 404 Check

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Domain 404 Check](actions/delete-v3-domain-404-check-id.md) | delete | Deletes a domain 404 check from Prerender.io. |
| [List Domain 404 Check](actions/get-v3-domain-404-check.md) | read | Retrieves domain 404 checks from Prerender.io. |
| [Create Domain 404 Check](actions/post-v3-domain-404-check.md) | create | Creates a domain 404 check in Prerender.io. |
| [Update Domain 404 Check](actions/put-v3-domain-404-check-id.md) | update | Updates a domain 404 check in Prerender.io. |

### Domain 404 Check Bulk

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain 404 Check Bulk](actions/post-v3-domain-404-check-bulk.md) | create | Creates bulk domain 404 checks in Prerender.io. |

### Domain 404 Check Toggle All

| Action | Operation | Description |
| --- | --- | --- |
| [Update Domain 404 Check Toggle All](actions/patch-v3-domain-404-check-toggle-all-enabled.md) | update | Updates all domain 404 checks in Prerender.io. |

### Domain Keyword Rankings

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Domain Keyword Rankings](actions/delete-v3-domain-keyword-rankings-id.md) | delete | Deletes a domain keyword ranking from Prerender.io. |
| [List Domain Keyword Rankings](actions/get-v3-domain-keyword-rankings.md) | read | Retrieves domain keyword rankings from Prerender.io. |
| [Get Domain Keyword Rankings](actions/get-v3-domain-keyword-rankings-id.md) | read | Retrieves a domain keyword ranking from Prerender.io. |
| [Create Domain Keyword Rankings](actions/post-v3-domain-keyword-rankings.md) | create | Creates a domain keyword ranking in Prerender.io. |
| [Update Domain Keyword Rankings](actions/put-v3-domain-keyword-rankings-id.md) | update | Updates a domain keyword ranking in Prerender.io. |

### Domains

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains](actions/get-v3-domains.md) | read | Retrieves domains from Prerender.io. |

### Domains Company Config

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains Company Config](actions/get-v3-domains-company-config.md) | read | Retrieves company domain config from Prerender.io. |

### Domains Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domains Config](actions/get-v3-domains-domain-config.md) | read | Retrieves config for a domain from Prerender.io. |
| [Update Domains Config](actions/patch-v3-domains-domain-config.md) | update | Updates config for a domain in Prerender.io. |

### Domains Last Cached Urls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domains Last Cached Urls](actions/get-v3-domains-domain-last-cached-urls.md) | read | Retrieves a domain's last cached URLs from Prerender.io. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [List Environment](actions/get-v3-environment.md) | read | Retrieves environment settings from Prerender.io. |
| [Update Environment](actions/patch-v3-environment.md) | update | Updates environment settings in Prerender.io. |

### Events History

| Action | Operation | Description |
| --- | --- | --- |
| [List Events History](actions/get-v3-events-history.md) | read | Retrieves event history from Prerender.io. |

### Gsc Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Gsc Integrations](actions/delete-v3-gsc-integrations.md) | delete | Deletes the GSC integration from Prerender.io. |
| [Create Gsc Integrations](actions/post-v3-gsc-integrations.md) | create | Creates a GSC integration in Prerender.io. |

### Gsc Integrations Sitemaps

| Action | Operation | Description |
| --- | --- | --- |
| [List Gsc Integrations Sitemaps](actions/get-v3-gsc-integrations-sitemaps.md) | read | Retrieves GSC integration sitemaps from Prerender.io. |

### Gsc Integrations Sitemaps Imports

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gsc Integrations Sitemaps Imports](actions/post-v3-gsc-integrations-sitemaps-imports.md) | create | Creates a GSC sitemap import in Prerender.io. |

### Gsc Integrations Sites

| Action | Operation | Description |
| --- | --- | --- |
| [List Gsc Integrations Sites](actions/get-v3-gsc-integrations-sites.md) | read | Retrieves GSC integration sites from Prerender.io. |

### Gsc Integrations Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Gsc Integrations Status](actions/get-v3-gsc-integrations-status.md) | read | Retrieves GSC integration status from Prerender.io. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/get-v3-notifications.md) | read | Retrieves notifications from Prerender.io. |
| [Get Notifications](actions/get-v3-notifications-id.md) | read | Retrieves a notification from Prerender.io. |

### Notifications Mark As Seen

| Action | Operation | Description |
| --- | --- | --- |
| [Update Notifications Mark As Seen](actions/patch-v3-notifications-mark-as-seen.md) | update | Updates notifications as seen in Prerender.io. |

### Referrals

| Action | Operation | Description |
| --- | --- | --- |
| [List Referrals](actions/get-v3-referrals.md) | read | Retrieves referrals from Prerender.io. |
| [Create Referrals](actions/post-v3-referrals.md) | create | Creates a referral in Prerender.io. |

### Referrals Stats

| Action | Operation | Description |
| --- | --- | --- |
| [List Referrals Stats](actions/get-v3-referrals-stats.md) | read | Retrieves referral stats from Prerender.io. |

### Render Queue Manual

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Render Queue Manual](actions/delete-v3-render-queue-manual.md) | delete | Deletes manual render queue entries from Prerender.io. |

### Renders Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Renders Report](actions/get-v3-renders-report.md) | read | Retrieves a renders report from Prerender.io. |

### Seo Score Details

| Action | Operation | Description |
| --- | --- | --- |
| [List Seo Score Details](actions/get-v3-seo-score-details.md) | read | Retrieves SEO score details from Prerender.io. |

### Seo Score Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Seo Score Summary](actions/get-v3-seo-score-summary.md) | read | Retrieves an SEO score summary from Prerender.io. |

### Seo Urls

| Action | Operation | Description |
| --- | --- | --- |
| [List Seo Urls](actions/get-v3-seo-urls.md) | read | Retrieves SEO URLs from Prerender.io. |

### Sitemap

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sitemap](actions/delete-v3-sitemap-id.md) | delete | Deletes a sitemap entry from Prerender.io. |
| [List Sitemap](actions/get-v3-sitemap.md) | read | Retrieves sitemap entries from Prerender.io. |
| [Get Sitemap](actions/get-v3-sitemap-id.md) | read | Retrieves a sitemap entry from Prerender.io. |
| [Update Sitemap](actions/patch-v3-sitemap-id.md) | update | Updates a sitemap entry in Prerender.io. |
| [Create Sitemap](actions/post-v3-sitemap.md) | create | Creates a sitemap entry in Prerender.io. |

### Sitemap Crawl

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sitemap Crawl](actions/post-v3-sitemap-id-crawl.md) | create | Starts a sitemap crawl in Prerender.io. |

### Sitemap Toggle All

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sitemap Toggle All](actions/patch-v3-sitemap-toggle-all-enabled.md) | update | Updates all sitemap entries in Prerender.io. |

### Tawkto Sign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tawkto Sign](actions/post-v3-tawkto-sign.md) | create | Creates a Tawk.to signature in Prerender.io. |

### Ui State

| Action | Operation | Description |
| --- | --- | --- |
| [List Ui State](actions/get-v3-ui-state.md) | read | Retrieves UI state from Prerender.io. |
| [Create Ui State](actions/post-v3-ui-state-type.md) | create | Creates a UI state entry in Prerender.io. |

### Urls

| Action | Operation | Description |
| --- | --- | --- |
| [List Urls](actions/get-v3-urls.md) | read | Retrieves URLs from Prerender.io. |
| [Create Urls](actions/post-v3-urls.md) | create | Creates a URL in Prerender.io. |

### Urls Cache

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Urls Cache](actions/delete-v3-urls-cache.md) | delete | Deletes cached URLs from Prerender.io. |

### Urls Cache Clear Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Urls Cache Clear Status](actions/get-v3-urls-cache-clear-status.md) | read | Retrieves URL cache clear status from Prerender.io. |

### Urls Count

| Action | Operation | Description |
| --- | --- | --- |
| [List Urls Count](actions/get-v3-urls-count.md) | read | Retrieves a URL count from Prerender.io. |

### Urls Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Urls Report](actions/get-v3-urls-report.md) | read | Retrieves a URLs report from Prerender.io. |

### User Event Log

| Action | Operation | Description |
| --- | --- | --- |
| [List User Event Log](actions/get-v3-user-event-log.md) | read | Retrieves the user event log from Prerender.io. |

### Userflow Sign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Userflow Sign](actions/post-v3-userflow-sign.md) | create | Creates a Userflow signature in Prerender.io. |

