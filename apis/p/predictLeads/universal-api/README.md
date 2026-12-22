# <img src="https://images.mindcloud.co/apps/icons/predict-leads_1775752379621.png" alt="PredictLeads logo" width="28" height="28"> PredictLeads: Universal API

Find company signals, job openings, technologies, and business connections

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/predictLeads/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://predictleads.com
- **Vendor API docs:** https://docs.predictleads.com/api_endpoints/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve API Subscription Information](actions/retrieve-api-subscription-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/retrieve-api-subscription-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Api Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve API Subscription Information](actions/retrieve-api-subscription-information.md) | read | Retrieves API subscription details from the PredictLeads API. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Financing Events](actions/list-company-financing-events.md) | read | Retrieves financing events for a PredictLeads company. |
| [List Company Technologies](actions/list-company-technologies.md) | read | Retrieves technologies used by a PredictLeads company. |
| [List Company Website Evolution](actions/list-company-website-evolution.md) | read | Retrieves website evolution for a PredictLeads company. |
| [List Followed Companies](actions/list-followed-companies.md) | read | Retrieves followed companies from the PredictLeads API. |
| [List Technology Companies](actions/list-technology-companies.md) | read | Retrieves companies using a technology from PredictLeads. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from the PredictLeads API. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from the PredictLeads API. |
| [List Portfolio Companies](actions/list-portfolio-companies.md) | read | Retrieves portfolio companies from the PredictLeads API. |
| [List Similar Companies](actions/list-similar-companies.md) | read | Retrieves similar companies from the PredictLeads API. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Connections](actions/list-company-connections.md) | read | Retrieves company connections from the PredictLeads API. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get News Event](actions/get-news-event.md) | read | Retrieves a news event from the PredictLeads API. |
| [List Company News Events](actions/list-company-news-events.md) | read | Retrieves news events for a PredictLeads company. |
| [List Financing Events](actions/list-financing-events.md) | read | Retrieves financing events from the PredictLeads API. |
| [List News Events](actions/list-news-events.md) | read | Retrieves news events from the PredictLeads API. |

### Job Postings

| Action | Operation | Description |
| --- | --- | --- |
| [List Startup Platform Posts](actions/list-startup-platform-posts.md) | read | Retrieves startup platform posts from the PredictLeads API. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Opening](actions/get-job-opening.md) | read | Retrieves a job opening from the PredictLeads API. |
| [List Company Job Openings](actions/list-company-job-openings.md) | read | Retrieves job openings for a PredictLeads company. |
| [List Job Openings](actions/list-job-openings.md) | read | Retrieves job openings from the PredictLeads API. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Follow Company](actions/follow-company.md) | create | Follows a company in the PredictLeads API. |
| [Get Technology](actions/get-technology.md) | read | Retrieves a technology from the PredictLeads API. |
| [List Technologies](actions/list-technologies.md) | read | Retrieves tracked technologies from the PredictLeads API. |
| [Unfollow Company](actions/unfollow-company.md) | delete | Unfollows a company in the PredictLeads API. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from the PredictLeads API. |
| [List Company Products](actions/list-company-products.md) | read | Retrieves products for a PredictLeads company. |
| [List Products](actions/list-products.md) | read | Retrieves products from the PredictLeads API. |

### Repositories

| Action | Operation | Description |
| --- | --- | --- |
| [List Company GitHub Repositories](actions/list-company-git-hub-repositories.md) | read | Retrieves GitHub repositories for a PredictLeads company. |

