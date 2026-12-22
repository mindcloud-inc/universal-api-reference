# <img src="https://images.mindcloud.co/apps/icons/cursion-icon_1775657900780.png" alt="Cursion logo" width="28" height="28"> Cursion: Universal API

Cursion is a website QA and performance monitoring platform for sites, pages, scans, tests, issues, schedules, alerts, reports, cases, and flow runs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cursion/latest
- **Category:** IT Operations / Observability
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cursion.dev
- **Vendor API docs:** https://docs.cursion.dev

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursion/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (37)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alert](actions/create-alert.md) | create |  |
| [Delete Alert](actions/delete-alert.md) | delete | Deletes an existing alert from Cursion. |
| [Get Alert](actions/get-alert.md) | read | Retrieves an existing alert from Cursion. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves a list of alerts from Cursion. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create |  |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Cursion. |
| [Generate Issue](actions/generate-issue.md) | create | Generates an issue from trigger data in Cursion. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an existing issue from Cursion. |
| [List Issues](actions/list-issues.md) | read | Retrieves a list of issues from Cursion. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Cursion. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Cursion. |
| [Delete Pages](actions/delete-pages.md) | delete | Deletes multiple existing pages from Cursion. |
| [Get Page](actions/get-page.md) | read | Retrieves an existing page from Cursion. |
| [List Pages](actions/list-pages.md) | read | Retrieves a list of pages from Cursion. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create |  |
| [Delete Report](actions/delete-report.md) | delete | Deletes an existing report from Cursion. |
| [Get Report](actions/get-report.md) | read | Retrieves an existing report from Cursion. |
| [List Reports](actions/list-reports.md) | read | Retrieves a list of reports from Cursion. |

### Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scan](actions/create-scan.md) | create | Creates a new scan in Cursion. |
| [Delete Scan](actions/delete-scan.md) | delete | Deletes an existing scan from Cursion. |
| [Get Lean Scan](actions/get-lean-scan.md) | read | Retrieves abbreviated scan details from Cursion. |
| [Get Scan](actions/get-scan.md) | read | Retrieves an existing scan from Cursion. |
| [List Scans](actions/list-scans.md) | read | Retrieves a list of scans from Cursion. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create |  |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes an existing schedule from Cursion. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves an existing schedule from Cursion. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves a list of schedules from Cursion. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in Cursion. |
| [Delete Site](actions/delete-site.md) | delete | Deletes an existing site from Cursion. |
| [Delete Sites](actions/delete-sites.md) | delete | Deletes multiple existing sites from Cursion. |
| [Get Site](actions/get-site.md) | read | Retrieves an existing site from Cursion. |
| [List Sites](actions/list-sites.md) | read | Retrieves a list of sites from Cursion. |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test](actions/create-test.md) | create | Creates a new test in Cursion. |
| [Delete Test](actions/delete-test.md) | delete | Deletes an existing test from Cursion. |
| [Get Lean Test](actions/get-lean-test.md) | read | Retrieves abbreviated test details from Cursion. |
| [Get Test](actions/get-test.md) | read | Retrieves an existing test from Cursion. |
| [List Tests](actions/list-tests.md) | read | Retrieves a list of tests from Cursion. |

