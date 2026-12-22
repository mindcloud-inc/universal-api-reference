# <img src="https://images.mindcloud.co/apps/icons/data8_1774631478379.png" alt="Data8 logo" width="28" height="28"> Data8: Universal API

Validate, cleanse, and enrich address, email, phone, location, name, country, and bank data with Data8 web services.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/data8/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.data-8.co.uk
- **Vendor API docs:** https://docs.data-8.co.uk/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Bank Account](actions/validate-bank-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-bank-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sortCode": "string"
  }
}'
```

## Actions (24)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Address](actions/fetch-address.md) | read | Retrieves an address from Data8 by address key. |
| [Find Address](actions/find-address.md) | read | Finds addresses in Data8 by town or street. |
| [Find Addresses by Locality Key](actions/find-addresses-by-locality-key.md) | read | Finds addresses in Data8 by locality key. |
| [Find Addresses by Street Key](actions/find-addresses-by-street-key.md) | read | Finds addresses in Data8 by street key. |
| [Find Full Address](actions/find-full-address.md) | read | Finds full address details in Data8 by town or street. |
| [Find Localities by Name](actions/find-localities-by-name.md) | read | Finds localities in Data8 by name. |
| [Find Localities by Postcode](actions/find-localities-by-postcode.md) | read | Finds localities in Data8 by postcode. |
| [Find Streets by Locality Key](actions/find-streets-by-locality-key.md) | read | Finds streets in Data8 by locality key. |
| [Find Streets by Name](actions/find-streets-by-name.md) | read | Finds streets in Data8 by locality name. |
| [Get Full Address](actions/get-full-address.md) | read | Retrieves a full address from Data8 by postcode. |
| [Validate Postcode](actions/validate-postcode.md) | read | Validates a submitted postcode with Data8. |

### Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Bank Account](actions/validate-bank-account.md) | read | Validates a bank account with Data8. |
| [Validate IBAN](actions/validate-iban.md) | read | Validates a submitted IBAN with Data8. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [Detect Country](actions/detect-country.md) | read | Detects a country from contact data in Data8. |
| [Detect Country from IP Address](actions/detect-country-from-ip-address.md) | read | Detects a country from an IP address in Data8. |

### Email Address

| Action | Operation | Description |
| --- | --- | --- |
| [Cleanse Email Address](actions/cleanse-email-address.md) | read | Cleanses an email address with Data8. |
| [Validate Email Address](actions/validate-email-address.md) | read | Validates an email address with Data8. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Towns](actions/autocomplete-towns.md) | read | Finds town name suggestions in Data8. |
| [Find Location](actions/find-location.md) | read | Finds location details in Data8 by postcode. |
| [Find Nearest Location](actions/find-nearest-location.md) | read | Finds the nearest location in Data8. |
| [Geocode Address](actions/geocode-address.md) | read | Geocodes a submitted address with Data8. |

### Name

| Action | Operation | Description |
| --- | --- | --- |
| [Clean Name](actions/clean-name.md) | read | Cleanses a submitted name with Data8. |
| [Parse Name](actions/parse-name.md) | read | Parses a submitted name with Data8. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Phone Number](actions/validate-phone-number.md) | read | Validates a phone number with Data8. |

