# <img src="https://images.mindcloud.co/apps/icons/google-contacts_1772575567011.png" alt="Google Contacts logo" width="28" height="28"> Google Contacts: Universal API

Organize contacts, update details, and manage contact photos

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleContacts/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://contacts.google.com
- **Vendor API docs:** https://developers.google.com/people/api/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Batch Get Contact Groups](actions/batch-get-contact-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleContacts/actions/batch-get-contact-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceNames": "Ava Chen"
  }
}'
```

## Actions (24)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Contacts](actions/batch-create-contacts.md) | create | Creates multiple new contacts in Google Contacts. |
| [Batch Delete Contacts](actions/batch-delete-contacts.md) | delete | Deletes multiple contacts from Google Contacts. |
| [Batch Get Contact Groups](actions/batch-get-contact-groups.md) | read | Retrieves multiple contact groups from Google Contacts. |
| [Batch Get People](actions/batch-get-people.md) | read | Retrieves multiple people from Google Contacts by resource name. |
| [Batch Update Contacts](actions/batch-update-contacts.md) | update | Updates multiple contacts in Google Contacts. |
| [Copy Other Contact To My Contacts Group](actions/copy-other-contact-to-my-contacts-group.md) | create | Copies an other contact to My Contacts in Google Contacts. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Google Contacts. |
| [Create Contact Group](actions/create-contact-group.md) | create | Creates a new contact group in Google Contacts. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Google Contacts. |
| [Delete Contact Group](actions/delete-contact-group.md) | delete | Deletes an existing contact group from Google Contacts. |
| [Delete Contact Photo](actions/delete-contact-photo.md) | delete | Deletes a contact photo from Google Contacts. |
| [Get Contact Group](actions/get-contact-group.md) | read | Retrieves a contact group from Google Contacts. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Google Contacts. |
| [List Contact Groups](actions/list-contact-groups.md) | read | Retrieves contact groups from Google Contacts. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves the authenticated user's contacts from Google Contacts. |
| [List Directory People](actions/list-directory-people.md) | read | Retrieves directory people from the authenticated user's domain in Google Contacts. |
| [List Other Contacts](actions/list-other-contacts.md) | read | Retrieves other contacts from Google Contacts. |
| [Modify Contact Group Members](actions/modify-contact-group-members.md) | update | Updates contact group membership in Google Contacts. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Google Contacts by search query. |
| [Search Directory People](actions/search-directory-people.md) | read | Finds directory people in Google Contacts by prefix query. |
| [Search Other Contacts](actions/search-other-contacts.md) | read | Finds other contacts in Google Contacts by search query. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Google Contacts. |
| [Update Contact Group](actions/update-contact-group.md) | update | Updates an existing contact group in Google Contacts. |
| [Update Contact Photo](actions/update-contact-photo.md) | update | Updates a contact photo in Google Contacts. |

