# <img src="https://images.mindcloud.co/apps/icons/user-check_1774882390177.png" alt="UserCheck logo" width="28" height="28"> UserCheck: Universal API

Validate emails, inspect domains, and manage domain blocklists

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/userCheck/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.usercheck.com
- **Vendor API docs:** https://www.usercheck.com/docs/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Status](actions/get-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userCheck/actions/get-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Blocklist Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domain to Blocklist](actions/add-domain-to-blocklist.md) | create | Adds a domain to the UserCheck blocklist. |
| [Bulk Add Domains to Blocklist](actions/bulk-add-domains-to-blocklist.md) | create | Adds multiple domains to the UserCheck blocklist. |
| [Get Blocklisted Domain](actions/get-blocklisted-domain.md) | read | Retrieves a blocklisted domain from UserCheck. |
| [List Blocklisted Domains](actions/list-blocklisted-domains.md) | read | Retrieves blocklisted domain entries from UserCheck. |
| [Remove Domain from Blocklist](actions/remove-domain-from-blocklist.md) | delete | Removes a domain from the UserCheck blocklist. |

### Domain Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Domain](actions/validate-domain.md) | read | Retrieves domain validation details from UserCheck. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Retrieves email validation details from UserCheck. |

### Gate Decision

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate Gate Decision](actions/evaluate-gate-decision.md) | create | Requests a gate decision from UserCheck. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status](actions/get-status.md) | read | Retrieves account status details from UserCheck. |

