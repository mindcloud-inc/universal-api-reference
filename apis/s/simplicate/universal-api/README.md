# <img src="https://images.mindcloud.co/apps/icons/simplicate_1773948311133.png" alt="Simplicate logo" width="28" height="28"> Simplicate: Universal API

Manage CRM, projects, hours, invoices, and HR workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simplicate/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simplicate.com/
- **Vendor API docs:** https://developer.simplicate.com/docs/api/v2/getting_started/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create |  |
| [Get Employee](actions/get-employee.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |
| [Update Employee](actions/update-employee.md) | update |  |

### Hour Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hour Entry](actions/create-hour-entry.md) | create |  |
| [Get Hour Entry](actions/get-hour-entry.md) | read |  |
| [List Hours](actions/list-hours.md) | read |  |
| [Update Hour Entry](actions/update-hour-entry.md) | update |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |
| [Update Organization](actions/update-organization.md) | update |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create |  |
| [List Payments](actions/list-payments.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Get Person](actions/get-person.md) | read |  |
| [List Persons](actions/list-persons.md) | read |  |
| [Update Person](actions/update-person.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Project Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read |  |
| [List Services](actions/list-services.md) | read |  |

### Quote Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote Template](actions/create-quote-template.md) | create |  |
| [Get Quote Template](actions/get-quote-template.md) | read |  |
| [List Quote Templates](actions/list-quote-templates.md) | read |  |
| [Update Quote Template](actions/update-quote-template.md) | update |  |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale](actions/create-sale.md) | create |  |
| [Get Sale](actions/get-sale.md) | read |  |
| [List Sales](actions/list-sales.md) | read |  |
| [Update Sale](actions/update-sale.md) | update |  |

