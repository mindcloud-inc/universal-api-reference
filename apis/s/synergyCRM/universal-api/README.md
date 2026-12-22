# <img src="https://images.mindcloud.co/apps/icons/synergy-crm_1776713064528.png" alt="SynergyCRM logo" width="28" height="28"> SynergyCRM: Universal API

Connect SynergyCRM with MindCloud to read CRM contacts, companies, deals, orders, products, tasks, entries, projects, and related status/reference records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/synergyCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://synergycrm.ru/
- **Vendor API docs:** https://api.synergycrm.ru/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synergyCRM/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entry](actions/get-entry.md) | read |  |
| [List Entries](actions/list-entries.md) | read |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal Stage Category](actions/get-deal-stage-category.md) | read |  |
| [Get Product Category](actions/get-product-category.md) | read |  |
| [Get Product Type](actions/get-product-type.md) | read |  |
| [List Deal Stage Categories](actions/list-deal-stage-categories.md) | read |  |
| [List Product Categories](actions/list-product-categories.md) | read |  |
| [List Product Types](actions/list-product-types.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal](actions/get-deal.md) | read |  |
| [List Deals](actions/list-deals.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal Stage](actions/get-deal-stage.md) | read |  |
| [List Deal Stages](actions/list-deal-stages.md) | read |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal Status](actions/get-deal-status.md) | read |  |
| [Get Order Status](actions/get-order-status.md) | read |  |
| [Get Product Status](actions/get-product-status.md) | read |  |
| [List Deal Statuses](actions/list-deal-statuses.md) | read |  |
| [List Order Statuses](actions/list-order-statuses.md) | read |  |
| [List Product Statuses](actions/list-product-statuses.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Diary Task](actions/get-diary-task.md) | read |  |
| [List Diary Tasks](actions/list-diary-tasks.md) | read |  |

