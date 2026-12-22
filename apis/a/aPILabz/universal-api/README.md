# <img src="https://images.mindcloud.co/apps/icons/images_1775766219919.png" alt="API Labz logo" width="28" height="28"> API Labz: Universal API

API Labz gives agents a broad catalog of AI, search, validation, lookup, document, and business utility APIs over a single bearer-auth REST surface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aPILabz/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://apilabz.com
- **Vendor API docs:** https://apilabz.apidog.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Email Validator](actions/email-validator.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPILabz/actions/email-validator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

## Actions (5)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Domain Lookup](actions/domain-lookup.md) | read | Retrieves domain information from API Labz. |
| [Domain WHOIS Lookup](actions/domain-whois-lookup.md) | read | Retrieves WHOIS details for a domain in API Labz. |

### Bank Infos

| Action | Operation | Description |
| --- | --- | --- |
| [IBAN Validator](actions/iban-validator.md) | read | Validates an IBAN with API Labz. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Email Validator](actions/email-validator.md) | read | Validates an email address with API Labz. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [VAT Validator](actions/vat-validator.md) | read | Validates a VAT number with API Labz. |

