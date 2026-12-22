# <img src="https://images.mindcloud.co/apps/icons/abstract-api-favicon_1777397377492.png" alt="Abstract VAT Validator logo" width="28" height="28"> Abstract VAT Validator: Universal API

Validate VAT numbers, calculate VAT amounts, and retrieve VAT category rates using Abstract's VAT Validation API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/abstractVATValidator/latest
- **Category:** Commerce / Accounting
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.abstractapi.com/api/vat-validation-rates-api
- **Vendor API docs:** https://docs.abstractapi.com/api/vat-validation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate VAT Number](actions/validate-vat-number.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractVATValidator/actions/validate-vat-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vat_number": "SE556656688001"
  }
}'
```

## Actions (3)

### Vat Calculation

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate VAT](actions/calculate-vat.md) | read | Calculates VAT-compliant pricing for a country in Abstract VAT Validator. |

### Vat Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get VAT Categories](actions/get-vat-categories.md) | read | Retrieves VAT rate categories for a country from Abstract VAT Validator. |

### Vat Registration

| Action | Operation | Description |
| --- | --- | --- |
| [Validate VAT Number](actions/validate-vat-number.md) | read | Validates a VAT number and returns company details from Abstract VAT Validator. |

