# <img src="https://images.mindcloud.co/apps/icons/page-vitals_1774895111462.png" alt="PageVitals logo" width="28" height="28"> PageVitals: Universal API

PageVitals: Monitor websites, tests, budgets, and performance opportunities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pageVitals/latest
- **Category:** IT Operations / Observability
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pagevitals.com
- **Vendor API docs:** https://pagevitals.com/docs/rest-api/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Websites](actions/list-websites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Budget](actions/create-budget.md) | create |  |
| [List Budgets](actions/list-budgets.md) | read |  |
| [Update Budget](actions/update-budget.md) | update |  |

### Crux Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page CrUX Timeline](actions/get-page-crux-timeline.md) | read |  |

### Field Testing Resource

| Action | Operation | Description |
| --- | --- | --- |
| [List Field Testing Resources](actions/list-field-testing-resources.md) | read |  |

### Multistep Run

| Action | Operation | Description |
| --- | --- | --- |
| [List Multistep Test Runs](actions/list-multistep-test-runs.md) | read |  |
| [Run All Multistep Tests](actions/run-all-multistep-tests.md) | create |  |
| [Run Multistep Test](actions/run-multistep-test.md) | create |  |

### Multistep Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Multistep Test](actions/create-multistep-test.md) | create |  |
| [Get Multistep Test](actions/get-multistep-test.md) | read |  |
| [List Multistep Tests](actions/list-multistep-tests.md) | read |  |
| [Update Multistep Test](actions/update-multistep-test.md) | update |  |

### Network Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Network Chart](actions/get-page-network-chart.md) | read |  |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Opportunity](actions/get-page-opportunity.md) | read |  |
| [List Page Opportunities](actions/list-page-opportunities.md) | read |  |
| [List Test Opportunities](actions/list-test-opportunities.md) | read |  |
| [List Website Opportunities](actions/list-website-opportunities.md) | read |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Add Settings Pages](actions/add-settings-pages.md) | create |  |
| [Get Page](actions/get-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |
| [List Settings Pages](actions/list-settings-pages.md) | read |  |
| [Update Settings Page](actions/update-settings-page.md) | update |  |

### Page Timeline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Timeline](actions/get-page-timeline.md) | read |  |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [Get Test](actions/get-test.md) | read |  |

### Test Series

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Series](actions/list-test-series.md) | read |  |
| [List Tests in Test Series](actions/list-tests-in-test-series.md) | read |  |
| [Run Tests](actions/run-tests.md) | create |  |

### Waterfall

| Action | Operation | Description |
| --- | --- | --- |
| [Get Test Waterfall](actions/get-test-waterfall.md) | read |  |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Add Website](actions/add-website.md) | create |  |
| [List Websites](actions/list-websites.md) | read |  |

