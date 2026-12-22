# <img src="https://images.mindcloud.co/apps/icons/leap_1777577045633.png" alt="Leap logo" width="28" height="28"> Leap: Universal API

Leap is a home-improvement CRM platform. This Stage 1 draft uses the provider-generated dashboard access token from Settings -> Developers and calls the official Leap REST API over Bearer authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leap/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://leaptodigital.com/
- **Vendor API docs:** https://docs.api.jobprogress.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Company Trades](actions/list-company-trades.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leap/actions/list-company-trades/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves item category records from Leap. |

### Company Trade

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Trades](actions/list-company-trades.md) | read | Retrieves company trade records from Leap. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves available country records from Leap. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Leap. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Leap. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from Leap. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Leap. |

### Division

| Action | Operation | Description |
| --- | --- | --- |
| [List Divisions](actions/list-divisions.md) | read | Retrieves company division records from Leap. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a new job in Leap. |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Leap. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves job records from Leap. |
| [Update Job](actions/update-job.md) | update | Updates an existing job in Leap. |

### Job Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Job Note](actions/add-job-note.md) | create | Creates a new note for a job in Leap. |
| [List Job Notes](actions/list-job-notes.md) | read | Retrieves notes for a job from Leap. |
| [Update Job Note](actions/update-job-note.md) | update | Updates an existing job note in Leap. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves available payment methods from Leap. |

### State

| Action | Operation | Description |
| --- | --- | --- |
| [List States](actions/list-states.md) | read | Retrieves states for a country from Leap. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves supplier records from Leap. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves company user records from Leap. |

### Workflow Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Stages](actions/list-workflow-stages.md) | read | Retrieves workflow stage records from Leap. |

