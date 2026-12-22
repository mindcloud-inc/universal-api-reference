# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-13-at-14_1773424314737.png" alt="ServiceTrade logo" width="28" height="28"> ServiceTrade: Universal API

Field service management platform for commercial contractors. ServiceTrade manages locations, assets, appointments, jobs, service requests, quotes, invoices, users, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/serviceTrade/latest
- **Category:** Support / Field Service
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://servicetrade.com
- **Vendor API docs:** https://api.servicetrade.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get OAuth2 Userinfo](actions/get-oauth2-userinfo.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceTrade/actions/get-oauth2-userinfo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset](actions/create-asset.md) | create | Creates a new asset in ServiceTrade. |
| [Get Asset by ID](actions/get-asset-by-id.md) | read | Retrieves an asset from ServiceTrade by ID. |
| [List Assets](actions/list-assets.md) | read | Retrieves all assets from ServiceTrade. |
| [Update Asset](actions/update-asset.md) | update | Updates an existing asset in ServiceTrade. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company by ID](actions/get-company-by-id.md) | read | Retrieves a company from ServiceTrade by ID. |
| [List Companies](actions/list-companies.md) | read | Retrieves all companies from ServiceTrade. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact by ID](actions/get-contact-by-id.md) | read | Retrieves a contact from ServiceTrade by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contacts from ServiceTrade. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in ServiceTrade. |
| [Get Job by ID](actions/get-job-by-id.md) | read | Retrieves a job from ServiceTrade by ID. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves all jobs from ServiceTrade. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in ServiceTrade. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location by ID](actions/get-location-by-id.md) | read | Retrieves a location from ServiceTrade by ID. |
| [List Locations](actions/list-locations.md) | read | Retrieves all locations from ServiceTrade. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in ServiceTrade. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in ServiceTrade. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in ServiceTrade. |
| [Get Quote by ID](actions/get-quote-by-id.md) | read | Retrieves a quote from ServiceTrade by ID. |
| [List Quotes](actions/list-quotes.md) | read | Retrieves all quotes from ServiceTrade. |
| [Update Quote](actions/update-quote.md) | update | Updates an existing quote in ServiceTrade. |

### Service Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Request](actions/create-service-request.md) | create | Creates a new service request in ServiceTrade. |
| [Get Service Request by ID](actions/get-service-request-by-id.md) | read | Retrieves a service request from ServiceTrade by ID. |
| [List Service Requests](actions/list-service-requests.md) | read | Retrieves all service requests from ServiceTrade. |
| [Update Service Request](actions/update-service-request.md) | update | Updates an existing service request in ServiceTrade. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get OAuth2 Userinfo](actions/get-oauth2-userinfo.md) | read |  |

