# <img src="https://images.mindcloud.co/apps/icons/echt-post-postcards_1775248243836.png" alt="EchtPost Postcards logo" width="28" height="28"> EchtPost Postcards: Universal API

Send physical postcards through EchtPost, inspect existing cards, contacts, and templates, and check or top up account credits.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/echtPostPostcards/latest
- **Category:** Marketing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://echtpost.de
- **Vendor API docs:** https://hilfe.echtpost.de/article/453/postkartenversand-uber-api-programmierschnittstelle

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/echtPostPostcards/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a saved contact from EchtPost Postcards. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves saved contacts from EchtPost Postcards. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card From Contact](actions/create-card-from-contact.md) | create | Creates a postcard for one contact in EchtPost Postcards. |
| [Create Card From Contact Data](actions/create-card-from-contact-data.md) | create | Creates a postcard from contact data in EchtPost Postcards. |
| [Create Card From Contact Group](actions/create-card-from-contact-group.md) | create | Creates postcards for a contact group in EchtPost Postcards. |
| [Create Card From Contact List](actions/create-card-from-contact-list.md) | create | Creates postcards for a contact list in EchtPost Postcards. |
| [Delete Card](actions/delete-card.md) | delete | Deletes a saved postcard from EchtPost Postcards. |
| [Get Card](actions/get-card.md) | read | Retrieves a saved postcard from EchtPost Postcards. |
| [List Cards](actions/list-cards.md) | read | Retrieves saved postcards from EchtPost Postcards. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a saved template from EchtPost Postcards. |
| [List Templates](actions/list-templates.md) | read | Retrieves saved templates from EchtPost Postcards. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Credits](actions/add-credits.md) | create | Adds postcard credits to your EchtPost Postcards account. |
| [Get Credits](actions/get-credits.md) | read | Retrieves your account balance from EchtPost Postcards. |

