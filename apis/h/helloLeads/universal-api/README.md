# <img src="https://images.mindcloud.co/apps/icons/favicon_1777306759028.png" alt="HelloLeads logo" width="28" height="28"> HelloLeads: Universal API

HelloLeads CRM API for listing lead lists, listing leads, and creating leads with API key plus authorized email authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/helloLeads/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://helloleads.io/
- **Vendor API docs:** https://app.helloleads.io/index.php/app/account/layout#/apisettings

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lead Lists](actions/list-lead-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/list-lead-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create |  |
| [List Leads](actions/list-leads.md) | read |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Lists](actions/list-lead-lists.md) | read |  |

