# <img src="https://images.mindcloud.co/apps/icons/explorium-icon_1775829739479.png" alt="Explorium logo" width="28" height="28"> Explorium: Universal API

Enrich businesses and prospects with data, signals, and events

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/exploriumAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.explorium.ai
- **Vendor API docs:** https://developers.explorium.ai/reference/businesses/businesses_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Active Credits Summary](actions/get-active-credits-summary.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exploriumAPI/actions/get-active-credits-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Businesses](actions/fetch-businesses.md) | read | Fetches businesses from Explorium API. |
| [Match Businesses](actions/match-businesses.md) | read | Matches businesses in Explorium API. |

### Business Autocomplete

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Businesses](actions/autocomplete-businesses.md) | read | Retrieves business autocomplete results from Explorium API. |

### Business Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Businesses Enrollments](actions/add-businesses-enrollments.md) | create | Adds business event enrollments in Explorium API. |
| [Delete Businesses Enrollments](actions/delete-businesses-enrollments.md) | delete | Deletes business event enrollments from Explorium API. |
| [Get Businesses Enrollments](actions/get-businesses-enrollments.md) | read | Retrieves business event enrollments from Explorium API. |
| [Update Businesses Enrollments](actions/update-businesses-enrollments.md) | update | Updates business event enrollments in Explorium API. |

### Business Event

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Businesses Events](actions/fetch-businesses-events.md) | read | Fetches business events from Explorium API. |

### Business Firmographics

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Firmographics](actions/enrich-firmographics.md) | read | Enriches businesses with firmographics in Explorium API. |

### Business Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Statistics](actions/get-business-statistics.md) | read | Retrieves business statistics from Explorium API. |

### Business Technographics

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Technographics](actions/enrich-technographics.md) | read | Enriches businesses with technographics in Explorium API. |

### Company Ratings

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company Ratings](actions/enrich-company-ratings.md) | read | Enriches businesses with company ratings in Explorium API. |

### Company Social Media

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company Social Media](actions/enrich-company-social-media.md) | read | Enriches businesses with company social media in Explorium API. |

### Contact Details

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Contact Details](actions/enrich-contact-details.md) | read | Enriches prospects with contact details in Explorium API. |

### Credit Consumption

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Consumption Aggregation](actions/get-credit-consumption-aggregation.md) | read | Retrieves credit consumption aggregation from Explorium API. |

### Credit Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Credits Summary](actions/get-active-credits-summary.md) | read | Retrieves active credits summary from Explorium API. |

### Financial Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Financial Metrics](actions/enrich-financial-metrics.md) | read | Enriches businesses with financial metrics in Explorium API. |

### Funding And Acquisitions

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Funding and Acquisitions](actions/enrich-funding-and-acquisitions.md) | read | Enriches businesses with funding and acquisitions in Explorium API. |

### Lookalike Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Lookalike Companies](actions/enrich-lookalike-companies.md) | read | Enriches businesses with lookalike companies in Explorium API. |

### Professional Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Professional Profile](actions/enrich-professional-profile.md) | read | Enriches prospects with professional profile data in Explorium API. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Prospects](actions/fetch-prospects.md) | read | Fetches prospects from Explorium API. |
| [Match Prospects](actions/match-prospects.md) | read | Matches prospects in Explorium API. |

### Prospect Autocomplete

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Prospects](actions/autocomplete-prospects.md) | read | Retrieves prospect autocomplete results from Explorium API. |

### Prospect Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Prospects Enrollments](actions/add-prospects-enrollments.md) | create | Adds prospect event enrollments in Explorium API. |
| [Delete Prospects Enrollments](actions/delete-prospects-enrollments.md) | delete | Deletes prospect event enrollments from Explorium API. |
| [Get Prospects Enrollments](actions/get-prospects-enrollments.md) | read | Retrieves prospect event enrollments from Explorium API. |
| [Update Prospects Enrollments](actions/update-prospects-enrollments.md) | update | Updates prospect event enrollments in Explorium API. |

### Prospect Event

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Prospects Events](actions/fetch-prospects-events.md) | read | Fetches prospect events from Explorium API. |

### Prospect Social Media

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Prospect Social Media](actions/enrich-prospect-social-media.md) | read | Enriches prospects with social media in Explorium API. |

### Prospect Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prospects Statistics](actions/get-prospects-statistics.md) | read | Retrieves prospect statistics from Explorium API. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create | Creates a webhook in Explorium API. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Explorium API. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Explorium API. |

### Webhook Connectivity

| Action | Operation | Description |
| --- | --- | --- |
| [Check Webhook Connectivity](actions/check-webhook-connectivity.md) | read | Checks webhook connectivity in Explorium API. |

### Website Content Changes

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Website Content Changes](actions/enrich-website-content-changes.md) | read | Enriches businesses with website content changes in Explorium API. |

### Website Keywords

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Website Keywords](actions/enrich-website-keywords.md) | read | Enriches businesses with website keywords in Explorium API. |

### Webstack

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Webstack](actions/enrich-webstack.md) | read | Enriches businesses with webstack data in Explorium API. |

### Workforce Trends

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Workforce Trends](actions/enrich-workforce-trends.md) | read | Enriches businesses with workforce trends in Explorium API. |

