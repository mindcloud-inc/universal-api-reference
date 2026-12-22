# <img src="https://images.mindcloud.co/apps/icons/truemail-icon-square_1775668517731.png" alt="TrueMail logo" width="28" height="28"> TrueMail: Universal API

Verify email addresses, inspect usage, and manage MailCop filters from TrueMail.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trueMail/latest
- **Category:** Communication / Email Communications
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailcop.net
- **Vendor API docs:** https://mailcop.net/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Usage](actions/check-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueMail/actions/check-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email](actions/verify-email.md) | read | Validates an email address in TrueMail. |
| [Verify Email MX](actions/verify-email-mx.md) | read | Validates an email address with MX checks in TrueMail. |
| [Verify Email SMTP](actions/verify-email-smtp.md) | read | Validates an email address with SMTP checks in TrueMail. |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Filter](actions/create-filter.md) | create | Creates a new blocklist filter in TrueMail. |
| [Delete Filter](actions/delete-filter.md) | delete | Deletes an existing blocklist filter from TrueMail. |
| [List Domain Filters](actions/list-domain-filters.md) | read | Retrieves saved domain filters from TrueMail. |
| [List Email Filters](actions/list-email-filters.md) | read | Retrieves saved email filters from TrueMail. |
| [List Filters](actions/list-filters.md) | read | Retrieves saved blocklist filters from TrueMail. |
| [List IP Filters](actions/list-ip-filters.md) | read | Retrieves saved IP address filters from TrueMail. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Check Usage](actions/check-usage.md) | read | Retrieves account usage details from TrueMail. |

