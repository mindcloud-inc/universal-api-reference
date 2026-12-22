# <img src="https://images.mindcloud.co/apps/icons/nova-crm-logo_1783997323094.png" alt="Nova logo" width="28" height="28"> Nova: Universal API

Nova CRM and lead-operations API for authenticating tenant access, listing live lead lists, creating leads, and updating lead records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nova/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://n0va.com
- **Vendor API docs:** https://app.n0va.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated Company](actions/get-authenticated-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nova/actions/get-authenticated-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated Company](actions/get-authenticated-company.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead](actions/add-lead.md) | create |  |
| [Update Lead](actions/update-lead.md) | update |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Lists](actions/get-live-lists.md) | read |  |

