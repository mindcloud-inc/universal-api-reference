# <img src="https://images.mindcloud.co/apps/icons/dfed75cf-1303-426b-9995-7286477317a1-0_1776441059933.png" alt="Loqate logo" width="28" height="28"> Loqate: Universal API

Find, validate, and retrieve addresses with Loqate

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loqate/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.loqate.com/
- **Vendor API docs:** https://docs.loqate.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Find Addresses](actions/find-addresses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loqate/actions/find-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Loqate"
  }
}'
```

## Actions (20)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Find Addresses](actions/find-addresses.md) | read | Finds addresses in Loqate by search text. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Validate Bank Accounts](actions/batch-validate-bank-accounts.md) | read | Validates multiple bank accounts with Loqate. |
| [Batch Validate Emails](actions/batch-validate-emails.md) | read | Validates multiple email addresses with Loqate. |
| [Detect Country From IP Address](actions/detect-country-from-ip-address.md) | read | Detects a country from an IP address with Loqate. |
| [Find Nearby International Places](actions/find-nearby-international-places.md) | read | Finds nearby international places with Loqate. |
| [Find Nearby UK Places](actions/find-nearby-uk-places.md) | read | Finds nearby UK places with Loqate. |
| [Find UK Location](actions/find-uk-location.md) | read | Finds a UK location with Loqate. |
| [Geocode International Location](actions/geocode-international-location.md) | read | Geocodes an international location with Loqate. |
| [Geocode UK Location](actions/geocode-uk-location.md) | read | Geocodes a UK location with Loqate. |
| [Get Country From Coordinates](actions/get-country-from-coordinates.md) | read | Retrieves a country from coordinates with Loqate. |
| [Get Directions](actions/get-directions.md) | read | Retrieves directions between locations from Loqate. |
| [Get Distance](actions/get-distance.md) | read | Retrieves the distance between locations from Loqate. |
| [Lookup UK Government Data By Postcode](actions/lookup-uk-government-data-by-postcode.md) | read | Retrieves UK government data from Loqate by postcode. |
| [Retrieve Address](actions/retrieve-address.md) | read | Retrieves an address from Loqate. |
| [Retrieve Bank Branch By Sort Code](actions/retrieve-bank-branch-by-sort-code.md) | read | Retrieves a bank branch from Loqate by sort code. |
| [Reverse Geocode International Coordinates](actions/reverse-geocode-international-coordinates.md) | read | Reverse geocodes international coordinates with Loqate. |
| [Validate Bank Account](actions/validate-bank-account.md) | read | Validates a bank account with Loqate. |
| [Validate Email](actions/validate-email.md) | read | Validates an email address with Loqate. |
| [Validate International Bank Account](actions/validate-international-bank-account.md) | read | Validates an international bank account with Loqate. |
| [Validate Phone](actions/validate-phone.md) | read | Validates a phone number with Loqate. |

