# <img src="https://images.mindcloud.co/apps/icons/a-pi_1774871264005.png" alt="44API logo" width="28" height="28"> 44API: Universal API

Validate VAT numbers and retrieve company data across countries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aPI/latest
- **Category:** Commerce / Accounting
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://44api.dev
- **Vendor API docs:** https://docs.44api.dev

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate VAT Number](actions/validate-vat-number.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPI/actions/validate-vat-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vatNumber": "string",
    "countryCode": "string"
  }
}'
```

## Actions (3)

### Ip Whitelist

| Action | Operation | Description |
| --- | --- | --- |
| [Manage IP Whitelist](actions/manage-ip-whitelist.md) | update | Manages the IP whitelist in 44API by adding, removing, or listing IPs. |

### System Status

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves API and upstream service status from 44API. |

### Vat Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate VAT Number](actions/validate-vat-number.md) | read | Validates a VAT number with 44API and returns company details. |

