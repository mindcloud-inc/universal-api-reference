# <img src="https://images.mindcloud.co/apps/icons/lead-iq_1774389785472.png" alt="LeadIQ logo" width="28" height="28"> LeadIQ: Universal API

Search and enrich people and company data with LeadIQ

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadIQ/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://leadiq.com
- **Vendor API docs:** https://developer.leadiq.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadIQ/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Grouped Advanced Search](actions/grouped-advanced-search.md) | read |  |
| [Search Company](actions/search-company.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Flat Advanced Search](actions/flat-advanced-search.md) | read |  |
| [Search People](actions/search-people.md) | read |  |
| [Submit Person Feedback](actions/submit-person-feedback.md) | update |  |

