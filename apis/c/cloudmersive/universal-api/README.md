# <img src="https://images.mindcloud.co/apps/icons/icon-1_1781294144232.png" alt="Cloudmersive logo" width="28" height="28"> Cloudmersive: Universal API

Cloudmersive provides validation, currency, barcode, OCR, virus scanning, conversion, and other utility APIs through a shared HTTPS endpoint and API key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudmersive/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudmersive.com
- **Vendor API docs:** https://api.cloudmersive.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Date and Time](actions/get-current-date-and-time.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersive/actions/get-current-date-and-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Check Country EU Membership](actions/check-country-eu-membership.md) | read | Checks EU membership for a country in Cloudmersive. |
| [Geocode Address](actions/geocode-address.md) | read | Geocodes an address in Cloudmersive. |
| [Get Country Currency](actions/get-country-currency.md) | read | Retrieves a country's currency from Cloudmersive. |
| [Get Country Region](actions/get-country-region.md) | read | Retrieves a country's region from Cloudmersive. |
| [Get Country Timezones](actions/get-country-timezones.md) | read | Retrieves country time zones from Cloudmersive. |
| [List ISO 3166-1 Countries](actions/list-iso31661-countries.md) | read | Retrieves ISO 3166-1 countries from Cloudmersive. |
| [Normalize Street Address](actions/normalize-street-address.md) | read | Normalizes a street address in Cloudmersive. |
| [Parse Address String](actions/parse-address-string.md) | read | Parses an address string in Cloudmersive. |
| [Reverse Geocode Address](actions/reverse-geocode-address.md) | read | Reverse geocodes coordinates into an address in Cloudmersive. |
| [Validate City and State or Province](actions/validate-city-and-state-or-province.md) | read | Validates a city and state or province in Cloudmersive. |
| [Validate Country](actions/validate-country.md) | read | Validates country information in Cloudmersive. |
| [Validate Postal Code](actions/validate-postal-code.md) | read | Validates a postal code in Cloudmersive. |
| [Validate State or Province](actions/validate-state-or-province.md) | read | Validates a state or province in Cloudmersive. |
| [Validate Street Address](actions/validate-street-address.md) | read | Validates a street address in Cloudmersive. |

### Currencyexchange

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Currencies](actions/list-available-currencies.md) | read | Retrieves available currencies and countries from Cloudmersive. |

### Datetime

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Date and Time](actions/get-current-date-and-time.md) | read | Retrieves the current date and time from Cloudmersive. |
| [Get Public Holidays](actions/get-public-holidays.md) | read | Retrieves public holidays by country and year in Cloudmersive. |
| [Parse Natural Language Date and Time](actions/parse-natural-language-date-and-time.md) | read | Parses a natural language date and time in Cloudmersive. |
| [Parse Structured Date and Time](actions/parse-structured-date-and-time.md) | read | Parses a structured date and time in Cloudmersive. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Check URL for Phishing Threats](actions/check-url-for-phishing-threats.md) | read | Checks a URL for phishing threats in Cloudmersive. |
| [Get Domain Quality Score](actions/get-domain-quality-score.md) | read | Retrieves a domain quality score from Cloudmersive. |
| [Get Domain WHOIS](actions/get-domain-whois.md) | read | Retrieves WHOIS data for a domain in Cloudmersive. |
| [Get Top-Level Domain From URL](actions/get-top-level-domain-from-url.md) | read | Retrieves a top-level domain from a URL in Cloudmersive. |
| [Validate Domain](actions/validate-domain.md) | read | Validates a domain in Cloudmersive. |
| [Validate URL Fully](actions/validate-url-fully.md) | read | Validates a URL fully in Cloudmersive. |
| [Validate URL Syntax](actions/validate-url-syntax.md) | read | Validates a URL syntactically in Cloudmersive. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email Fully](actions/validate-email-fully.md) | read | Fully validates an email address in Cloudmersive. |
| [Validate Email Partially](actions/validate-email-partially.md) | read | Partially validates an email address in Cloudmersive. |
| [Validate Email Syntax](actions/validate-email-syntax.md) | read | Validates an email address syntactically in Cloudmersive. |

### Ipaddress

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Intelligence](actions/get-ip-intelligence.md) | read | Retrieves IP intelligence from Cloudmersive. |

