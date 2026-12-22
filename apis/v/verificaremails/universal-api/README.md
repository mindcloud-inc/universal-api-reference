# <img src="https://images.mindcloud.co/apps/icons/cropped-icono-verificaremails-32x32_1775761213045.png" alt="Verificaremails logo" width="28" height="28"> Verificaremails: Universal API

Validate emails, run batch checks, and inspect account credits

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/verificaremails/latest
- **Category:** Communication / Email Communications
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.verificaremails.com
- **Vendor API docs:** https://dashboard.verificaremails.com/documentation/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Credits](actions/get-all-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verificaremails/actions/get-all-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Address Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Batch Status](actions/get-address-batch-status.md) | read | Retrieves an address batch validation status from Verificaremails. |

### Address Batch Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address Batch Validation](actions/create-address-batch-validation.md) | create | Creates an address batch validation in Verificaremails. |

### Address Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Address Input](actions/validate-single-address-input.md) | read | Retrieves an address validation result from Verificaremails. |

### Complete Name Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Complete Name Batch Status](actions/get-complete-name-batch-status.md) | read | Retrieves a complete name batch validation status from Verificaremails. |

### Complete Name Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Complete Name Input](actions/validate-single-complete-name-input.md) | read | Retrieves a complete name validation result from Verificaremails. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Credits](actions/get-address-credits.md) | read | Retrieves available address verification credits from Verificaremails. |
| [Get All Credits](actions/get-all-credits.md) | read | Retrieves available credits for all Verificaremails services. |
| [Get Complete Name Credits](actions/get-complete-name-credits.md) | read | Retrieves available complete name credits from Verificaremails. |
| [Get Email Credits](actions/get-email-credits.md) | read | Retrieves available email verification credits from Verificaremails. |
| [Get Fuzzy Search Name Credits](actions/get-fuzzy-search-name-credits.md) | read | Retrieves available fuzzy search name credits from Verificaremails. |
| [Get Name Credits](actions/get-name-credits.md) | read | Retrieves available name verification credits from Verificaremails. |
| [Get Phone Credits](actions/get-phone-credits.md) | read | Retrieves available phone verification credits from Verificaremails. |
| [Get Phone MNP Credits](actions/get-phone-mnp-credits.md) | read | Retrieves available phone MNP credits from Verificaremails. |
| [Get Phone Syntactic Credits](actions/get-phone-syntactic-credits.md) | read | Retrieves available phone syntactic credits from Verificaremails. |

### Email Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Batch Status](actions/get-email-batch-status.md) | read | Retrieves an email batch validation status from Verificaremails. |

### Email Batch Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Batch Validation](actions/create-email-batch-validation.md) | create | Creates an email batch validation in Verificaremails. |

### Email Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Email Input](actions/validate-single-email-input.md) | read | Retrieves an email validation result from Verificaremails. |

### Fuzzy Search Name Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fuzzy Search Name Batch Status](actions/get-fuzzy-search-name-batch-status.md) | read | Retrieves a fuzzy search name batch validation status from Verificaremails. |

### Fuzzy Search Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Fuzzy Search Name Input](actions/validate-single-fuzzy-search-name-input.md) | read | Retrieves a fuzzy search name validation result from Verificaremails. |

### Name Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Name Batch Status](actions/get-name-batch-status.md) | read | Retrieves a name batch validation status from Verificaremails. |

### Name Batch Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Name Batch Validation](actions/create-name-batch-validation.md) | create | Creates a name batch validation in Verificaremails. |

### Name Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Name Input](actions/validate-single-name-input.md) | read | Retrieves a name validation result from Verificaremails. |

### Phone Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Batch Status](actions/get-phone-batch-status.md) | read | Retrieves a phone batch validation status from Verificaremails. |

### Phone Batch Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phone Batch Validation](actions/create-phone-batch-validation.md) | create | Creates a phone batch validation in Verificaremails. |

### Phone Mnp Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone MNP Batch Status](actions/get-phone-mnp-batch-status.md) | read | Retrieves a phone MNP batch validation status from Verificaremails. |

### Phone Mnp Batch Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phone MNP Batch Validation](actions/create-phone-mnp-batch-validation.md) | create | Creates a phone MNP batch validation in Verificaremails. |

### Phone Mnp Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Phone MNP Input](actions/validate-single-phone-mnp-input.md) | read | Retrieves a phone MNP validation result from Verificaremails. |

### Phone Syntactic Batch Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Syntactic Batch Status](actions/get-phone-syntactic-batch-status.md) | read | Retrieves a phone syntactic batch validation status from Verificaremails. |

### Phone Syntactic Batch Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phone Syntactic Batch Validation](actions/create-phone-syntactic-batch-validation.md) | create | Creates a phone syntactic batch validation in Verificaremails. |

### Phone Syntactic Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Phone Syntactic Input](actions/validate-single-phone-syntactic-input.md) | read | Retrieves a phone syntactic validation result from Verificaremails. |

### Phone Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Phone Input](actions/validate-single-phone-input.md) | read | Retrieves a phone validation result from Verificaremails. |

