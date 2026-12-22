# <img src="https://images.mindcloud.co/apps/icons/mailrook-icon-192_1775680974383.png" alt="MailRook Email Validation logo" width="28" height="28"> MailRook Email Validation: Universal API

Validate and enrich email addresses and domains with MailRook's email validation API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailRookEmailValidation/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailrook.com
- **Vendor API docs:** https://mailrook.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Email](actions/validate-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailRookEmailValidation/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (6)

### Domain Enrichment

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Domain](actions/enrich-domain.md) | read | Retrieves enrichment data from MailRook for a domain. |

### Domain Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Input](actions/enrich-input.md) | read | Retrieves enrichment data from MailRook for an email or domain. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validates an email address in MailRook. |

### Email Enrichment

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Email](actions/enrich-email.md) | read | Retrieves enrichment data from MailRook for an email address. |

### Validation Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Validation Batch](actions/submit-validation-batch.md) | create | Submits a batch of email addresses for validation in MailRook. |

### Validation Batch Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Batch Results](actions/get-validation-batch-results.md) | read | Retrieves email validation batch results from MailRook. |

