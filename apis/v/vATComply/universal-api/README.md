# <img src="https://images.mindcloud.co/apps/icons/v-atcomply_1777039091777.png" alt="VAT Comply logo" width="28" height="28"> VAT Comply: Universal API

Validate VAT numbers and IBANs, and fetch VAT and FX rates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vATComply/latest
- **Category:** Commerce / Accounting
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vatcomply.com
- **Vendor API docs:** https://www.vatcomply.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Health](actions/check-api-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/check-api-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Api Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Information](actions/get-api-information.md) | read | Retrieves API information from VAT Comply. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves a list of countries from VAT Comply. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves supported currencies from VAT Comply. |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exchange Rates](actions/get-exchange-rates.md) | read | Retrieves exchange rates from VAT Comply. |

### Geolocation

| Action | Operation | Description |
| --- | --- | --- |
| [Geolocate Request IP](actions/geolocate-request-ip.md) | read | Retrieves request IP geolocation from VAT Comply. |

### Health Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Health](actions/check-api-health.md) | read | Retrieves API health status from VAT Comply. |

### Iban Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate IBAN](actions/validate-iban.md) | read | Validates an IBAN in VAT Comply. |

### Readiness Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Readiness](actions/check-api-readiness.md) | read | Retrieves API readiness status from VAT Comply. |

### Vat Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List VAT Rates](actions/list-vat-rates.md) | read | Retrieves VAT rates from VAT Comply. |

### Vat Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate VAT Number](actions/validate-vat-number.md) | read | Validates a VAT number in VAT Comply. |

