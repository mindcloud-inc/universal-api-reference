# <img src="https://images.mindcloud.co/apps/icons/favicon-getanewsletter-com-48x48_1776260536402.png" alt="Get a Newsletter logo" width="28" height="28"> Get a Newsletter: Universal API

Create, send, and analyze newsletters and subscriber data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/getANewsletter/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getanewsletter.com
- **Vendor API docs:** https://api.getanewsletter.com/v3/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getANewsletter/actions/list-contacts/run" \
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
| [List Contacts](actions/list-contacts.md) | read | Lists contacts in Get a Newsletter. |

