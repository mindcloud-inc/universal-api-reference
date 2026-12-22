# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1775675266368.png" alt="EZContact logo" width="28" height="28"> EZContact: Universal API

WhatsApp automation platform with JSON-RPC API support for contacts, templates, and outbound messaging.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eZContact/latest
- **Category:** Communication / Team Messaging
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ezcontact.ai
- **Vendor API docs:** https://ezcontact.ai/en/integraciones/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Contacts](actions/search-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZContact/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Search Contacts](actions/search-contacts.md) | read |  |

