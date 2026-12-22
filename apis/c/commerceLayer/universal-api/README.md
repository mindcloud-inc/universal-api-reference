# <img src="https://images.mindcloud.co/apps/icons/commerce-layer_1774880169141.png" alt="Commerce Layer logo" width="28" height="28"> Commerce Layer: Universal API

Manage markets, inventory, orders, pricing, and promotions across channels

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/commerceLayer/latest
- **Category:** Commerce
- **Actions:** 59
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://commercelayer.io
- **Vendor API docs:** https://docs.commercelayer.io/core-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Markets](actions/list-markets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commerceLayer/actions/list-markets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (59)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create |  |
| [Delete Address](actions/delete-address.md) | delete |  |
| [Get Address](actions/get-address.md) | read |  |
| [List Addresses](actions/list-addresses.md) | read |  |
| [Update Address](actions/update-address.md) | update |  |

### Avalara Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Avalara Account](actions/create-avalara-account.md) | create |  |
| [List Avalara Accounts](actions/list-avalara-accounts.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Group](actions/create-customer-group.md) | create |  |
| [Delete Customer Group](actions/delete-customer-group.md) | delete |  |
| [Get Customer Group](actions/get-customer-group.md) | read |  |
| [List Customer Groups](actions/list-customer-groups.md) | read |  |
| [Update Customer Group](actions/update-customer-group.md) | update |  |

### Inventory Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inventory Model](actions/create-inventory-model.md) | create |  |
| [Delete Inventory Model](actions/delete-inventory-model.md) | delete |  |
| [Get Inventory Model](actions/get-inventory-model.md) | read |  |
| [List Inventory Models](actions/list-inventory-models.md) | read |  |
| [Update Inventory Model](actions/update-inventory-model.md) | update |  |

### Manual Tax Calculator

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manual Tax Calculator](actions/create-manual-tax-calculator.md) | create |  |
| [Delete Manual Tax Calculator](actions/delete-manual-tax-calculator.md) | delete |  |
| [Get Manual Tax Calculator](actions/get-manual-tax-calculator.md) | read |  |
| [List Manual Tax Calculators](actions/list-manual-tax-calculators.md) | read |  |
| [Update Manual Tax Calculator](actions/update-manual-tax-calculator.md) | update |  |

### Market

| Action | Operation | Description |
| --- | --- | --- |
| [Create Market](actions/create-market.md) | create |  |
| [Delete Market](actions/delete-market.md) | delete |  |
| [Get Market](actions/get-market.md) | read |  |
| [List Markets](actions/list-markets.md) | read |  |
| [Update Market](actions/update-market.md) | update |  |

### Merchant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Merchant](actions/create-merchant.md) | create |  |
| [Delete Merchant](actions/delete-merchant.md) | delete |  |
| [Get Merchant](actions/get-merchant.md) | read |  |
| [List Merchants](actions/list-merchants.md) | read |  |
| [Update Merchant](actions/update-merchant.md) | update |  |

### Price List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Price List](actions/create-price-list.md) | create |  |
| [Delete Price List](actions/delete-price-list.md) | delete |  |
| [Get Price List](actions/get-price-list.md) | read |  |
| [List Price Lists](actions/list-price-lists.md) | read |  |
| [Update Price List](actions/update-price-list.md) | update |  |

### Shipping Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipping Category](actions/create-shipping-category.md) | create |  |
| [Delete Shipping Category](actions/delete-shipping-category.md) | delete |  |
| [Get Shipping Category](actions/get-shipping-category.md) | read |  |
| [List Shipping Categories](actions/list-shipping-categories.md) | read |  |
| [Update Shipping Category](actions/update-shipping-category.md) | update |  |

### Sku

| Action | Operation | Description |
| --- | --- | --- |
| [Create SKU](actions/create-sku.md) | create |  |

### Stock Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stock Location](actions/create-stock-location.md) | create |  |
| [Delete Stock Location](actions/delete-stock-location.md) | delete |  |
| [Get Stock Location](actions/get-stock-location.md) | read |  |
| [List Stock Locations](actions/list-stock-locations.md) | read |  |
| [Update Stock Location](actions/update-stock-location.md) | update |  |

### Tax Calculator

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Calculators](actions/list-tax-calculators.md) | read |  |

### Tax Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax Category](actions/create-tax-category.md) | create |  |
| [Delete Tax Category](actions/delete-tax-category.md) | delete |  |
| [Get Tax Category](actions/get-tax-category.md) | read |  |
| [List Tax Categories](actions/list-tax-categories.md) | read |  |
| [Update Tax Category](actions/update-tax-category.md) | update |  |

### Tax Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tax Rule](actions/create-tax-rule.md) | create |  |
| [Delete Tax Rule](actions/delete-tax-rule.md) | delete |  |
| [Get Tax Rule](actions/get-tax-rule.md) | read |  |
| [List Tax Rules](actions/list-tax-rules.md) | read |  |
| [Update Tax Rule](actions/update-tax-rule.md) | update |  |

