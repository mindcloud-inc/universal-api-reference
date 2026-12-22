# <img src="https://images.mindcloud.co/apps/icons/favicon-www-listrak-com-64x64_1782479376848.png" alt="Listrak Email logo" width="28" height="28"> Listrak Email: Universal API

Manage contacts, campaigns, and email analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/listrakEmail/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.listrak.com
- **Vendor API docs:** https://api.listrak.com/email

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get List](actions/get-list.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/get-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listID": "string"
  }
}'
```

## Actions (7)

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read |  |
| [Get Transactional Message](actions/get-transactional-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |
| [List Transactional Messages](actions/list-transactional-messages.md) | read |  |

### Transactional Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Email](actions/send-transactional-email.md) | create |  |

