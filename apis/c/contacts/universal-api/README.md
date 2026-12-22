# <img src="https://images.mindcloud.co/apps/icons/815b880eed83e2e1f1422f49fc5af4cf24b7e075_1775249300880.png" alt="Contacts+ logo" width="28" height="28"> Contacts+: Universal API

Manage contacts, tags, teams, and contact photos

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/contacts/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.contactsplus.com/
- **Vendor API docs:** https://www.contactsplus.com/developers/contacts-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contacts/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves current account details from Contacts+. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Contacts+. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Contacts+. |
| [List Contacts by ID](actions/list-contacts-by-id.md) | read | Retrieves contacts from Contacts+ by ID. |
| [Manage Contact Tags](actions/manage-contact-tags.md) | update | Adds or removes tags on Contacts+ contacts. |
| [Scroll Contacts](actions/scroll-contacts.md) | read | Retrieves contacts from Contacts+ using a scroll cursor. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Contacts+ by search query. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Contacts+. |
| [Upload Contact Photo](actions/upload-contact-photo.md) | update | Uploads a photo for an existing Contacts+ contact. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Contacts+. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Contacts+. |
| [List Tags by ID](actions/list-tags-by-id.md) | read | Retrieves tags from Contacts+ by ID. |
| [Scroll Tags](actions/scroll-tags.md) | read | Retrieves tags from Contacts+ using a scroll cursor. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Contacts+. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves available team details from Contacts+. |

