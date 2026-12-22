# <img src="https://images.mindcloud.co/apps/icons/charla_1774898304449.png" alt="Charla logo" width="28" height="28"> Charla: Universal API

Manage contacts, conversations, knowledge base articles, and categories through the Charla Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/charla/latest
- **Category:** Support / Ticketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://charla.com
- **Vendor API docs:** https://charla.com/public-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/charla/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Article](actions/delete-article.md) | delete | Deletes an existing article from Charla. |
| [Get Article](actions/get-article.md) | read | Retrieves an article from Charla. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from Charla. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Charla. |
| [Save Article](actions/save-article.md) | create | Saves an article record in Charla. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Charla. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Charla. |
| [Save Contact](actions/save-contact.md) | create | Saves a contact record in Charla. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Charla. |

