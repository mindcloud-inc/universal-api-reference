# <img src="https://images.mindcloud.co/apps/icons/id-gi-vz-gku-k-logos_1777499499813.png" alt="Everbill logo" width="28" height="28"> Everbill: Universal API

Manage invoices, expenses, accounting documents, and business contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/everbill/latest
- **Category:** Commerce / Accounting
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.everbill.com/
- **Vendor API docs:** https://api.everbill.eu/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Articles](actions/list-articles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everbill/actions/list-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (41)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Sign In](actions/sign-in.md) | read | Retrieves an access token from Everbill. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates a new article in Everbill. |
| [Get Article](actions/get-article.md) | read | Retrieves an article from Everbill. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from Everbill. |
| [Update Article](actions/update-article.md) | update | Updates an existing article in Everbill. |

### Article Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article Category](actions/create-article-category.md) | create | Creates a new article category in Everbill. |
| [List Article Categories](actions/list-article-categories.md) | read | Retrieves article categories from Everbill. |

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Add Bill Item](actions/add-bill-item.md) | create | Creates a new bill item in Everbill. |
| [Add Bill Transaction](actions/add-bill-transaction.md) | create | Creates a new bill transaction in Everbill. |
| [Create Bill](actions/create-bill.md) | create | Creates a new bill in Everbill. |
| [Get Bill](actions/get-bill.md) | read | Retrieves a bill from Everbill. |
| [List Bills](actions/list-bills.md) | read | Retrieves bills from Everbill. |
| [Update Bill](actions/update-bill.md) | update | Updates an existing bill in Everbill. |

### Cost Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cost Unit](actions/create-cost-unit.md) | create | Creates a new cost unit in Everbill. |
| [Get Cost Unit](actions/get-cost-unit.md) | read | Retrieves a cost unit from Everbill. |
| [List Cost Units](actions/list-cost-units.md) | read | Retrieves cost units from Everbill. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Everbill. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Everbill. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Everbill. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Everbill. |

### Distributor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Distributor](actions/create-distributor.md) | create | Creates a new distributor in Everbill. |
| [Get Distributor](actions/get-distributor.md) | read | Retrieves a distributor from Everbill. |
| [List Distributors](actions/list-distributors.md) | read | Retrieves distributors from Everbill. |
| [Update Distributor](actions/update-distributor.md) | update | Updates an existing distributor in Everbill. |

### Document Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document PDF](actions/get-document-pdf.md) | read | Retrieves a document PDF from Everbill. |

### Incoming Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incoming Bill](actions/create-incoming-bill.md) | create | Creates a new incoming bill in Everbill. |
| [Get Incoming Bill](actions/get-incoming-bill.md) | read | Retrieves an incoming bill from Everbill. |
| [List Incoming Bills](actions/list-incoming-bills.md) | read | Retrieves incoming bills from Everbill. |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Offer Item](actions/add-offer-item.md) | create | Creates a new offer item in Everbill. |
| [Create Offer](actions/create-offer.md) | create | Creates a new offer in Everbill. |
| [Get Offer](actions/get-offer.md) | read | Retrieves an offer from Everbill. |
| [List Offers](actions/list-offers.md) | read | Retrieves offers from Everbill. |
| [Update Offer](actions/update-offer.md) | update | Updates an existing offer in Everbill. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Add Order Item](actions/add-order-item.md) | create | Creates a new order item in Everbill. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Everbill. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Everbill. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Everbill. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Everbill. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Everbill. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Everbill. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Everbill. |

