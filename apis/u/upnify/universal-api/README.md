# <img src="https://images.mindcloud.co/apps/icons/images-1_1774285893546.jpeg" alt="Upnify logo" width="28" height="28"> Upnify: Universal API

Upnify CRM REST API wrapper for prospects, clients, opportunities, sales, companies, catalogs, and reports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/upnify/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://upnify.com/
- **Vendor API docs:** https://desarrollo.upnify.com/api-rest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upnify/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Upnify. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Upnify. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Upnify. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Upnify. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Upnify. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Upnify. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Upnify. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Upnify. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Upnify. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Upnify. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Contacts](actions/list-company-contacts.md) | read | Retrieves contacts for a company in Upnify. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an existing opportunity from Upnify. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from Upnify. |
| [List Client Opportunities](actions/list-client-opportunities.md) | read | Retrieves opportunities for a client in Upnify. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from Upnify. |
| [List Prospect Opportunities](actions/list-prospect-opportunities.md) | read | Retrieves opportunities for a prospect in Upnify. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in Upnify. |

### Opportunity Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Estimates](actions/list-sales-estimates.md) | read | Retrieves sales estimates from Upnify. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Sale Payments](actions/list-sale-payments.md) | read | Retrieves payments for a sale in Upnify. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Upnify. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Upnify. |
| [List Opportunity Products](actions/list-opportunity-products.md) | read | Retrieves products for an opportunity in Upnify. |
| [List Products](actions/list-products.md) | read | Retrieves products from Upnify. |
| [List Sale Products](actions/list-sale-products.md) | read | Retrieves products for a sale in Upnify. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Upnify. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prospect](actions/create-prospect.md) | create | Creates a new prospect in Upnify. |
| [Delete Prospect](actions/delete-prospect.md) | delete | Deletes an existing prospect from Upnify. |
| [Get Prospect](actions/get-prospect.md) | read | Retrieves a prospect from Upnify. |
| [List Prospects](actions/list-prospects.md) | read | Retrieves prospects from Upnify. |
| [Update Prospect](actions/update-prospect.md) | update | Updates an existing prospect in Upnify. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale](actions/create-sale.md) | create | Creates a new sale in Upnify. |
| [Delete Sale](actions/delete-sale.md) | delete | Deletes an existing sale from Upnify. |
| [Get Sale](actions/get-sale.md) | read | Retrieves a sale from Upnify. |
| [List Sales](actions/list-sales.md) | read | Retrieves sales from Upnify. |
| [Update Sale](actions/update-sale.md) | update | Updates an existing sale in Upnify. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Upnify. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Upnify. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Upnify. |
| [List Users](actions/list-users.md) | read | Retrieves users from Upnify. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Upnify. |

