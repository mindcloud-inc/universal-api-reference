# <img src="https://images.mindcloud.co/apps/icons/one-suite_1776701800248.png" alt="OneSuite logo" width="28" height="28"> OneSuite: Universal API

All-in-one business platform for agencies to manage CRM, projects, clients, invoices, and documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneSuite/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://onesuite.io/
- **Vendor API docs:** https://rest-api.onesuite.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Opportunity Stages](actions/get-opportunity-stages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/get-opportunity-stages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Company to Client](actions/convert-company-to-client.md) | update | Converts a company to a client in OneSuite. |
| [Create Company](actions/create-company.md) | create | Creates a company in OneSuite. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from OneSuite. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from OneSuite. |
| [Update Company](actions/update-company.md) | update | Updates a company in OneSuite. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Person to Company](actions/connect-person-to-company.md) | update | Connects a person to a company in OneSuite. |
| [Connect Person to Opportunity](actions/connect-person-to-opportunity.md) | update | Connects a person to an opportunity in OneSuite. |
| [Create Person](actions/create-person.md) | create | Creates a person in OneSuite. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from OneSuite. |
| [List Company People](actions/list-company-people.md) | read | Retrieves a company's people from OneSuite. |
| [List People](actions/list-people.md) | read | Retrieves people from OneSuite. |
| [Update Person](actions/update-person.md) | update | Updates a person in OneSuite. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in OneSuite. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from OneSuite. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from OneSuite. |
| [Update Client](actions/update-client.md) | update | Updates a client in OneSuite. |
| [Update Client Priority](actions/update-client-priority.md) | update | Updates a client's priority in OneSuite. |
| [Update Client Status](actions/update-client-status.md) | update | Updates a client's status in OneSuite. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in OneSuite. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from OneSuite. |
| [List Client Invoices](actions/list-client-invoices.md) | read | Retrieves a client's invoices from OneSuite. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from OneSuite. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an invoice in OneSuite. |
| [Update Invoice Status](actions/update-invoice-status.md) | update | Updates an invoice payment status in OneSuite. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Connect Opportunity to Company](actions/connect-opportunity-to-company.md) | update | Connects an opportunity to a company in OneSuite. |
| [Convert Opportunity to Client](actions/convert-opportunity-to-client.md) | update | Converts an opportunity to a client in OneSuite. |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates an opportunity in OneSuite. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from OneSuite. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from OneSuite. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an opportunity in OneSuite. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Project](actions/create-client-project.md) | create | Creates a project for a client in OneSuite. |
| [Create Project](actions/create-project.md) | create | Creates a project in OneSuite. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from OneSuite. |
| [List Client Projects](actions/list-client-projects.md) | read | Retrieves a client's projects from OneSuite. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from OneSuite. |
| [Update Project](actions/update-project.md) | update | Updates a project in OneSuite. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity Stages](actions/get-opportunity-stages.md) | read | Retrieves opportunity stages from OneSuite. |
| [Update Opportunity Stage](actions/update-opportunity-stage.md) | update | Updates an opportunity stage in OneSuite. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [List Section Tasks](actions/list-section-tasks.md) | read | Retrieves tasks for a project section in OneSuite. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Sections](actions/list-project-sections.md) | read | Retrieves sections for a project in OneSuite. |

