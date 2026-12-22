# <img src="https://images.mindcloud.co/apps/icons/idl-bs-yi-yy9-logos_1773947287113.jpeg" alt="Simpro logo" width="28" height="28"> Simpro: Universal API

Manage jobs, customers, quotes, and invoices in Simpro

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpro/latest
- **Category:** Support / Field Service
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.simprogroup.com/
- **Vendor API docs:** https://developer.simprogroup.com/apidoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpro/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Item](actions/get-catalog-item.md) | read |  |
| [List Catalogs](actions/list-catalogs.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Customer Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Payments](actions/list-customer-payments.md) | read |  |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Items](actions/list-inventory-items.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Get Job](actions/get-job.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |
| [Update Job](actions/update-job.md) | update |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create |  |
| [Get Quote](actions/get-quote.md) | read |  |
| [List Quotes](actions/list-quotes.md) | read |  |
| [Update Quote](actions/update-quote.md) | update |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedules](actions/list-schedules.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create |  |
| [Get Site](actions/get-site.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |
| [Update Site](actions/update-site.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Orders / Job Cards](actions/list-work-orders-job-cards.md) | read |  |

