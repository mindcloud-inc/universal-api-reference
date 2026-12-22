# <img src="https://images.mindcloud.co/apps/icons/jaldi_1774619155517.png" alt="Jaldi logo" width="28" height="28"> Jaldi: Universal API

Manage Jaldi lead campaigns and send or retrieve leads through Jaldi webhook APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jaldi/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://jalditech.com
- **Vendor API docs:** https://jalditech.com/support/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Leads](actions/list-leads.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaldi/actions/list-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Jaldi. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Jaldi. |

