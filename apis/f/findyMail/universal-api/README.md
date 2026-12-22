# <img src="https://images.mindcloud.co/apps/icons/findy-mail_1776107834615.png" alt="FindyMail logo" width="28" height="28"> FindyMail: Universal API

FindyMail provides B2B data enrichment APIs for finding verified work emails, verifying email deliverability, finding phone numbers, enriching companies, finding employees, and reverse email lookup.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/findyMail/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.findymail.com
- **Vendor API docs:** https://www.findymail.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email](actions/verify-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "john@example.com"
  }
}'
```

## Actions (7)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company](actions/enrich-company.md) | read | Retrieves company enrichment data from FindyMail. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Find Email](actions/find-email.md) | read | Finds a verified email in FindyMail. |
| [Find People](actions/find-people.md) | read | Finds people in FindyMail. |
| [Find Phone Number](actions/find-phone-number.md) | read | Finds a phone number in FindyMail. |
| [Reverse Email Lookup](actions/reverse-email-lookup.md) | read | Finds contact details in FindyMail by email address. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Verifies an email address with FindyMail. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Start Lead Search](actions/start-lead-search.md) | read | Starts a lead search in FindyMail. |

