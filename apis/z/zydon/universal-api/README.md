# <img src="https://images.mindcloud.co/apps/icons/zydon_1775164885712.png" alt="Zydon logo" width="28" height="28"> Zydon: Universal API

Access Zydon's sales API for partners, orders, products, pricing, categories, sellers, companies, stock, and financial data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zydon/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zydon.com.br
- **Vendor API docs:** https://docs.zydon.com.br/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zydon/actions/list-companies/run" \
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

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand](actions/get-brand.md) | read | Retrieves brand details from Zydon. |
| [List Brands](actions/list-brands.md) | read | Retrieves brand records from Zydon. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves category details from Zydon. |
| [List Categories](actions/list-categories.md) | read | Retrieves category records from Zydon. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from Zydon. |
| [List Companies](actions/list-companies.md) | read | Retrieves company records from Zydon. |

### Financial

| Action | Operation | Description |
| --- | --- | --- |
| [List Financials](actions/list-financials.md) | read | Retrieves financial records from Zydon. |
| [List Financials By Order](actions/list-financials-by-order.md) | read | Retrieves financial records for an order from Zydon. |

### Measure Unit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Measure Unit](actions/get-measure-unit.md) | read | Retrieves measure unit details from Zydon. |
| [List Measure Units](actions/list-measure-units.md) | read | Retrieves measure units from Zydon. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves order details from Zydon. |
| [List Orders](actions/list-orders.md) | read | Retrieves order records from Zydon. |

### Partner

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner](actions/get-partner.md) | read | Retrieves partner details from Zydon. |
| [List Partners](actions/list-partners.md) | read | Retrieves partner records from Zydon. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves payment method details from Zydon. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Zydon. |

### Price Table

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price Table](actions/get-price-table.md) | read | Retrieves price table details from Zydon. |
| [List Price Tables](actions/list-price-tables.md) | read | Retrieves price tables from Zydon. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves product details from Zydon. |
| [List Products](actions/list-products.md) | read | Retrieves product records from Zydon. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves profile details from Zydon. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profile records from Zydon. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale](actions/get-sale.md) | read | Retrieves sale details from Zydon. |
| [List Sales](actions/list-sales.md) | read | Retrieves sales records from Zydon. |

### Seller

| Action | Operation | Description |
| --- | --- | --- |
| [Get Seller](actions/get-seller.md) | read | Retrieves seller details from Zydon. |
| [List Sellers](actions/list-sellers.md) | read | Retrieves seller records from Zydon. |

### Variation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Variation](actions/get-variation.md) | read | Retrieves variation details from Zydon. |
| [List Variations](actions/list-variations.md) | read | Retrieves variation records from Zydon. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouse](actions/get-warehouse.md) | read | Retrieves warehouse details from Zydon. |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouse records from Zydon. |

