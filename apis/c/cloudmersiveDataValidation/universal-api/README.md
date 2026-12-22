# <img src="https://images.mindcloud.co/apps/icons/cloudmersive-icon_1777991382978.png" alt="Cloudmersive Data Validation logo" width="28" height="28"> Cloudmersive Data Validation: Universal API

Validate emails, domains, URLs, IP addresses, addresses, phone numbers, VAT numbers, names, and text inputs using the Cloudmersive Data Validation API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudmersiveDataValidation/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudmersive.com/validate-api
- **Vendor API docs:** https://api.cloudmersive.com/docs/validate.asp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Intelligence](actions/get-ip-intelligence.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/get-ip-intelligence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "value": "string"
  }
}'
```

## Actions (23)

### Address Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Street Address](actions/validate-street-address.md) | read | Validates a street address with Cloudmersive Data Validation. |

### Country Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Country](actions/validate-country.md) | read | Validates country information with Cloudmersive Data Validation. |

### Domain Quality

| Action | Operation | Description |
| --- | --- | --- |
| [Score Domain Quality](actions/score-domain-quality.md) | read | Scores domain quality with Cloudmersive Data Validation. |

### Domain Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Domain Name](actions/validate-domain-name.md) | read | Validates a domain name with Cloudmersive Data Validation. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Email Servers](actions/check-email-servers.md) | read | Checks email servers for an address with Cloudmersive Data Validation. |
| [Fully Validate Email Address](actions/fully-validate-email-address.md) | read | Fully validates an email address with Cloudmersive Data Validation. |
| [Validate Email Address Syntax Only](actions/validate-email-address-syntax-only.md) | read | Validates email address syntax with Cloudmersive Data Validation. |

### Ip Bot Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check IP Bot Status](actions/check-ip-bot-status.md) | read | Checks whether an IP is a bot client. |

### Ip Geolocation

| Action | Operation | Description |
| --- | --- | --- |
| [Geolocate IP Address](actions/geolocate-ip-address.md) | read | Geolocates an IP address with Cloudmersive Data Validation. |

### Ip Intelligence

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Intelligence](actions/get-ip-intelligence.md) | read | Retrieves IP intelligence from Cloudmersive Data Validation. |

### Ip Threat

| Action | Operation | Description |
| --- | --- | --- |
| [Check IP Threat](actions/check-ip-threat.md) | read | Checks an IP address for threats with Cloudmersive Data Validation. |

### Name Parse

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Full Name](actions/parse-full-name.md) | read | Parses a full name with Cloudmersive Data Validation. |

### Phone Number Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Phone Number](actions/validate-phone-number.md) | read | Validates a phone number with Cloudmersive Data Validation. |

### Postal Code Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Postal Code](actions/validate-postal-code.md) | read | Validates a postal code with Cloudmersive Data Validation. |

### Text Input Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check SQL Injection](actions/check-sql-injection.md) | read | Checks text input for SQL injection with Cloudmersive Data Validation. |
| [Check XSS](actions/check-xss.md) | read | Checks text input for XSS with Cloudmersive Data Validation. |

### Tor Exit Node Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Tor Exit Node](actions/check-tor-exit-node.md) | read | Checks whether an IP is a Tor node. |

### Url Threat Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check URL Phishing Threat](actions/check-url-phishing-threat.md) | read | Checks a URL for phishing threats with Cloudmersive Data Validation. |
| [Check URL Safety Threat](actions/check-url-safety-threat.md) | read | Checks a URL for safety threats with Cloudmersive Data Validation. |
| [Check URL SSRF Threat](actions/check-url-ssrf-threat.md) | read | Checks a URL for SSRF threats with Cloudmersive Data Validation. |

### Url Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Fully Validate URL](actions/fully-validate-url.md) | read | Fully validates a URL with Cloudmersive Data Validation. |
| [Validate URL Syntax](actions/validate-url-syntax.md) | read | Validates URL syntax with Cloudmersive Data Validation. |

### Vat Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate VAT Number](actions/validate-vat-number.md) | read | Validates a VAT number with Cloudmersive Data Validation. |

