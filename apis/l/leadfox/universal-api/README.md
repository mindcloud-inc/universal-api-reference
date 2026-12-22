# <img src="https://images.mindcloud.co/apps/icons/id-kwm3wwj-n-1774465550426_1774465555124.jpeg" alt="Leadfox logo" width="28" height="28"> Leadfox: Universal API

Capture leads, automate marketing, and manage customer campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadfox/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leadfox.co/
- **Vendor API docs:** https://cdn.leadfox.co/upload/7/api_leadfox_12_12-2017.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadfox/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact History](actions/get-contact-history.md) | read |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read |  |

