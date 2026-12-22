# <img src="https://images.mindcloud.co/apps/icons/conta-azul-icon-square_1775767753815.png" alt="Conta Azul logo" width="28" height="28"> Conta Azul: Universal API

Conta Azul Pro ERP API for people, inventory, sales, finance, contracts, acquittances, and invoices using OAuth 2.0 bearer tokens.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/contaAzulAPI/latest
- **Category:** Commerce / Accounting
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://contaazul.com
- **Vendor API docs:** https://developers.contaazul.com/auth

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Connected Company](actions/get-connected-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contaAzulAPI/actions/get-connected-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Bank Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Financial Account Current Balance](actions/get-financial-account-current-balance.md) | read |  |
| [List Financial Accounts](actions/list-financial-accounts.md) | read |  |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Search Accounts Payable](actions/search-accounts-payable.md) | read |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read |  |
| [List DRE Categories](actions/list-dre-categories.md) | read |  |
| [List Ecommerce Categories](actions/list-ecommerce-categories.md) | read |  |
| [List Product Categories](actions/list-product-categories.md) | read |  |
| [List Product CESTs](actions/list-product-cests.md) | read |  |
| [List Product NCMs](actions/list-product-ncms.md) | read |  |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connected Company](actions/get-connected-company.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read |  |
| [Get Person By Legacy ID](actions/get-person-by-legacy-id.md) | read |  |
| [List People](actions/list-people.md) | read |  |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Contract Number](actions/get-next-contract-number.md) | read |  |
| [List Contracts](actions/list-contracts.md) | read |  |

### Cost Centers

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Centers](actions/list-cost-centers.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sale Printable](actions/get-sale-printable.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Salespeople](actions/list-salespeople.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice By Key](actions/get-invoice-by-key.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [List Service Invoices](actions/list-service-invoices.md) | read |  |
| [Search Accounts Receivable](actions/search-accounts-receivable.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Financial Installment](actions/get-financial-installment.md) | read |  |
| [List Changed Financial Events](actions/list-changed-financial-events.md) | read |  |
| [List Financial Event Installments](actions/list-financial-event-installments.md) | read |  |
| [List Financial Transfers](actions/list-financial-transfers.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [List Ecommerce Brands](actions/list-ecommerce-brands.md) | read |  |
| [List Product Units Of Measure](actions/list-product-units-of-measure.md) | read |  |
| [List Products](actions/list-products.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Opening Balances](actions/list-opening-balances.md) | read |  |

### Sales Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [List Sale Items](actions/list-sale-items.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next Sale Number](actions/get-next-sale-number.md) | read |  |
| [Get Sale](actions/get-sale.md) | read |  |
| [Search Sales](actions/search-sales.md) | read |  |

### Settlements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Acquittance](actions/get-acquittance.md) | read |  |
| [List Acquittances By Installment](actions/list-acquittances-by-installment.md) | read |  |

