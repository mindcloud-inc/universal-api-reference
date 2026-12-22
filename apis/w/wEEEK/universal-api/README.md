# <img src="https://images.mindcloud.co/apps/icons/favicon-developers-weeek-net-48x48_1776696359525.png" alt="WEEEK logo" width="28" height="28"> WEEEK: Universal API

WEEEK public API access for CRM contacts and organizations using a workspace access token.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wEEEK/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weeek.net/
- **Vendor API docs:** https://developers.weeek.net/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wEEEK/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Delete Organization](actions/delete-organization.md) | delete |  |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |
| [Update Organization](actions/update-organization.md) | update |  |

