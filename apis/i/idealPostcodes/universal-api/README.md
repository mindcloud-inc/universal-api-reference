# <img src="https://images.mindcloud.co/apps/icons/ideal-postcodes_1774361762759.png" alt="Ideal Postcodes logo" width="28" height="28"> Ideal Postcodes: Universal API

Search, validate, and manage addresses, places, emails, and phone numbers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/idealPostcodes/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ideal-postcodes.co.uk
- **Vendor API docs:** https://docs.ideal-postcodes.co.uk/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Lookup Postcode](actions/lookup-postcode.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/idealPostcodes/actions/lookup-postcode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postcode": "SW1A 2AA"
  }
}'
```

## Actions (13)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Cleanse Address](actions/cleanse-address.md) | read | Finds the closest matching address in Ideal Postcodes. |
| [Extract Addresses](actions/extract-addresses.md) | read | Finds addresses in Ideal Postcodes by text query. |
| [Find Address](actions/find-address.md) | read | Finds address suggestions in Ideal Postcodes by text query. |
| [Resolve Address](actions/resolve-address.md) | read | Retrieves a UK address from Ideal Postcodes by address ID. |
| [Retrieve Address](actions/retrieve-address.md) | read | Retrieves a US address from Ideal Postcodes by address ID. |
| [Retrieve by UDPRN](actions/retrieve-by-udprn.md) | read | Retrieves an address from Ideal Postcodes by UDPRN. |
| [Retrieve by UMPRN](actions/retrieve-by-umprn.md) | read | Retrieves a multiple occupancy address from Ideal Postcodes by UMPRN. |
| [Verify Address](actions/verify-address.md) | read | Verifies and standardizes a US address in Ideal Postcodes. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Email Validation](actions/email-validation.md) | read | Validates an email address in Ideal Postcodes. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Phone Number Validation](actions/phone-number-validation.md) | read | Validates a phone number in Ideal Postcodes. |

### Place

| Action | Operation | Description |
| --- | --- | --- |
| [Find Place](actions/find-place.md) | read | Finds place suggestions in Ideal Postcodes by text query. |
| [Resolve Place](actions/resolve-place.md) | read | Retrieves a place from Ideal Postcodes by place ID. |

### Postcode

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Postcode](actions/lookup-postcode.md) | read | Retrieves addresses from Ideal Postcodes for a UK postcode. |

