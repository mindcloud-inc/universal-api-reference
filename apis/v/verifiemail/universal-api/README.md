# <img src="https://images.mindcloud.co/apps/icons/verifiemail_1774871267128.png" alt="verifi.email logo" width="28" height="28"> verifi.email: Universal API

Validate email addresses and check email-authentication domain health with the verifi.email API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/verifiemail/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://verifi.email
- **Vendor API docs:** https://verifi.email/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Email](actions/validate-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifiemail/actions/validate-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (4)

### Bulk Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Validate Emails](actions/bulk-validate-emails.md) | read | Retrieves bulk email validation results from verifi.email using a JSON array. |
| [Bulk Validate Emails CSV](actions/bulk-validate-emails-csv.md) | read | Retrieves bulk email validation results from verifi.email using the emails query parameter. |

### Domain Health

| Action | Operation | Description |
| --- | --- | --- |
| [Check Domain Health](actions/check-domain-health.md) | read | Check a domain's email-authentication health and return SPF, DKIM, DMARC, and BIMI scores with recommendations. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validate a single email address and return deliverability checks, including syntax, MX, spoofing, and disposable-provider details. |

