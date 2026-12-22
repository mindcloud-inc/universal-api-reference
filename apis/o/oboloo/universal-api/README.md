# <img src="https://images.mindcloud.co/apps/icons/68db9914a8adc6265028bb3b-reverse-o-logo-very_1774907077370.png" alt="Oboloo logo" width="28" height="28"> Oboloo: Universal API

Cloud procurement platform for supplier management, sourcing, contract management, and savings management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oboloo/latest
- **Category:** Commerce / Procurement
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://oboloo.com/
- **Vendor API docs:** https://oboloo.app/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oboloo/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Oboloo. |

### Contract Document Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Document Type](actions/create-contract-document-type.md) | create | Creates a new contract document type in Oboloo. |
| [List Contract Document Types](actions/list-contract-document-types.md) | read | Retrieves contract document types from Oboloo. |

### Contract Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Type](actions/create-contract-type.md) | create | Creates a new contract type in Oboloo. |
| [List Contract Types](actions/list-contract-types.md) | read | Retrieves contract types from Oboloo. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Currencies](actions/list-active-currencies.md) | read | Retrieves active currencies from Oboloo. |

### Industry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Industry](actions/create-industry.md) | create | Creates a new industry in Oboloo. |
| [List Industries](actions/list-industries.md) | read | Retrieves industries from Oboloo. |

### Payment Term

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Term](actions/create-payment-term.md) | create | Creates a new payment term in Oboloo. |
| [List Payment Terms](actions/list-payment-terms.md) | read | Retrieves payment terms from Oboloo. |

### Saving Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saving Type](actions/create-saving-type.md) | create | Creates a new saving type in Oboloo. |
| [List Saving Types](actions/list-saving-types.md) | read | Retrieves saving types from Oboloo. |

### Subcategory

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subcategory](actions/create-subcategory.md) | create | Creates a new subcategory in Oboloo. |
| [List Subcategories](actions/list-subcategories.md) | read | Retrieves subcategories from Oboloo. |

### Subindustry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subindustry](actions/create-subindustry.md) | create | Creates a new subindustry in Oboloo. |
| [List Subindustries](actions/list-subindustries.md) | read | Retrieves subindustries from Oboloo. |

### Supplier Document Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier Document Type](actions/create-supplier-document-type.md) | create | Creates a new supplier document type in Oboloo. |
| [List Supplier Document Types](actions/list-supplier-document-types.md) | read | Retrieves supplier document types from Oboloo. |

### Supplier Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier Type](actions/create-supplier-type.md) | create | Creates a new supplier type in Oboloo. |
| [List Supplier Types](actions/list-supplier-types.md) | read | Retrieves supplier types from Oboloo. |

