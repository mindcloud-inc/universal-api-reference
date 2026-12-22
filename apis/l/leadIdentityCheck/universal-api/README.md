# <img src="https://images.mindcloud.co/apps/icons/lead-identity-check-icon_1775679093271.png" alt="Lead Identity Check logo" width="28" height="28"> Lead Identity Check: Universal API

Verify lead identity using Lead Identity Check filters and lead scoring signals across phone, email, and address inputs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadIdentityCheck/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://leadidentitycheck.com
- **Vendor API docs:** https://leadidentitycheck.com/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate Connection](actions/authenticate-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadIdentityCheck/actions/authenticate-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Filter Categories](actions/list-filter-categories.md) | read |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Lead](actions/verify-lead.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate Connection](actions/authenticate-connection.md) | read |  |

