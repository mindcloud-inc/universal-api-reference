# <img src="https://images.mindcloud.co/apps/icons/id8-spb-inn-1775588093824_1775588151418.png" alt="ShinyStat logo" width="28" height="28"> ShinyStat: Universal API

Analyze traffic, conversions, and visitor behavior

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shinyStat/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.shinystat.com
- **Vendor API docs:** https://www.shinystat.com/en/guida.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Sign In](actions/sign-in.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shinyStat/actions/sign-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Countryvisit

| Action | Operation | Description |
| --- | --- | --- |
| [List Country Visits](actions/list-country-visits.md) | read |  |

### Landingpage

| Action | Operation | Description |
| --- | --- | --- |
| [List Landing Pages](actions/list-landing-pages.md) | read | Retrieves landing page metrics from ShinyStat. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Sign In](actions/sign-in.md) | read | Retrieves an authenticated session from ShinyStat. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bounce Rate](actions/get-bounce-rate.md) | read | Retrieves the bounce rate from ShinyStat. |
| [Get Summary Dashboard](actions/get-summary-dashboard.md) | read | Retrieves the summary dashboard from ShinyStat. |
| [Get Time On Site](actions/get-time-on-site.md) | read | Retrieves time on site metrics from ShinyStat. |
| [List Average Time On Pages](actions/list-average-time-on-pages.md) | read | Retrieves average time on page metrics from ShinyStat. |
| [List Bounce Visits](actions/list-bounce-visits.md) | read | Retrieves bounce visit metrics from ShinyStat. |
| [List Daily Unique Visitors](actions/list-daily-unique-visitors.md) | read | Retrieves daily unique visitor metrics from ShinyStat. |
| [List Latest Visits (100/200/500)](actions/list-latest-visits100200500.md) | read | Retrieves the latest 100, 200, or 500 visits from ShinyStat. |
| [List Latest 15 Visits](actions/list-latest15-visits.md) | read | Retrieves the latest 15 visits from ShinyStat. |
| [List Monthly Unique Visitors](actions/list-monthly-unique-visitors.md) | read | Retrieves monthly unique visitor metrics from ShinyStat. |
| [List New Visitors](actions/list-new-visitors.md) | read | Retrieves new visitor metrics from ShinyStat. |
| [List New Vs Returning Visitors](actions/list-new-vs-returning-visitors.md) | read | Retrieves new versus returning visitor metrics from ShinyStat. |
| [List Page Views](actions/list-page-views.md) | read | Retrieves page view report data from ShinyStat. |
| [List Page Views Per Visit](actions/list-page-views-per-visit.md) | read | Retrieves page views per visit from ShinyStat. |
| [List Requests Per Page](actions/list-requests-per-page.md) | read | Retrieves requests per page from ShinyStat. |
| [List Time On Each Page](actions/list-time-on-each-page.md) | read | Retrieves time on page metrics for each page from ShinyStat. |
| [List Visit Frequency](actions/list-visit-frequency.md) | read | Retrieves visit frequency metrics from ShinyStat. |
| [List Visits](actions/list-visits.md) | read | Retrieves visit report data from ShinyStat. |
| [List Visits By Hour](actions/list-visits-by-hour.md) | read | Retrieves hourly visit metrics from ShinyStat. |
| [List Visits By Week](actions/list-visits-by-week.md) | read | Retrieves weekly visit metrics from ShinyStat. |
| [List Weekly Unique Visitors](actions/list-weekly-unique-visitors.md) | read | Retrieves weekly unique visitor metrics from ShinyStat. |

