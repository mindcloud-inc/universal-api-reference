# <img src="https://images.mindcloud.co/apps/icons/417-4177058-discover-any-social-profile-with-uproc-for-linkedin_1775043624617.png" alt="UProc logo" width="28" height="28"> UProc: Universal API

Run uProc data processors to validate, enrich, transform, and retrieve data across personal, company, communication, finance, product, text, internet, image, and utility categories.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uProc/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uproc.io
- **Vendor API docs:** https://docs.uproc.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Credit Card Checksum](actions/check-credit-card-checksum.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uProc/actions/check-credit-card-checksum/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credit_card": "4024007151839544"
  }
}'
```

## Actions (31)

### Address Match

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exact Address by Search](actions/get-exact-address-by-search.md) | read |  |

### Address Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Exact Address Exists](actions/check-exact-address-exists.md) | read |  |

### Adult Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Adult](actions/check-age-is-adult.md) | read |  |

### Age Equality Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Ages Are Equal](actions/check-ages-are-equal.md) | read |  |

### Age Greater Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Greater](actions/check-age-is-greater.md) | read |  |

### Age Lower Or Equal Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Lower or Equal](actions/check-age-is-lower-or-equal.md) | read |  |

### Age Lower Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Lower](actions/check-age-is-lower.md) | read |  |

### Age Range Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Age Range by Date](actions/get-age-range-by-date.md) | read |  |

### Age Range Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Between](actions/check-age-is-between.md) | read |  |

### Age Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Age by Date](actions/get-age-by-date.md) | read |  |

### Age Threshold Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Greater or Equal](actions/check-age-is-greater-or-equal.md) | read |  |

### Asin Existence Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check ASIN Exists](actions/check-asin-exists.md) | read |  |

### Asin Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASIN by EAN](actions/get-asin-by-ean.md) | read |  |

### Asin Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check ASIN Is Valid](actions/check-asin-is-valid.md) | read |  |

### Bank Account Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check ES Bank Account Is Valid](actions/check-es-bank-account-is-valid.md) | read |  |

### Bic Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check BIC Is Valid](actions/check-bic-is-valid.md) | read |  |

### Card Number Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Credit Card Checksum](actions/check-credit-card-checksum.md) | read |  |

### Coordinate Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Coordinates Are Valid](actions/check-coordinates-are-valid.md) | read |  |

### Coordinates Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coordinates by Search](actions/get-coordinates-by-search.md) | read |  |

### Credit Card Type Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Card Type by Number](actions/get-credit-card-type-by-number.md) | read |  |

### Forties Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is in the Forties](actions/check-age-is-in-the-forties.md) | read |  |

### Iban Lookup Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get IBAN Lookup](actions/get-iban-lookup.md) | read |  |

### Iban Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get IBAN by Account](actions/get-iban-by-account.md) | read |  |

### Iban Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check IBAN Is Valid](actions/check-iban-is-valid.md) | read |  |

### Normalized Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Normalized Address](actions/get-normalized-address.md) | read |  |

### Parsed Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parsed Address](actions/get-parsed-address.md) | read |  |

### Retirement Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is Retired](actions/check-age-is-retired.md) | read |  |

### Speech Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Advanced Speech by Text](actions/get-advanced-speech-by-text.md) | read |  |
| [Get Speech by Text](actions/get-speech-by-text.md) | read |  |

### Street Number Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Street Number Exists](actions/check-street-number-exists.md) | read |  |

### Twenties Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Age Is in the Twenties](actions/check-age-is-in-the-twenties.md) | read |  |

