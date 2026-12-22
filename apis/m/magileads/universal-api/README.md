# <img src="https://images.mindcloud.co/apps/icons/magileads-icon_1775681553005.png" alt="Magileads logo" width="28" height="28"> Magileads: Universal API

Magileads is a B2B prospecting and multichannel outreach platform for lead generation, contact management, and PRM workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/magileads/latest
- **Category:** Marketing
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.magileads.com
- **Vendor API docs:** https://api.magileads.net

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List PRM Statuses](actions/list-prm-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/magileads/actions/list-prm-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Blacklist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blacklist](actions/create-blacklist.md) | create | Creates a new blacklist in Magileads. |
| [Delete Blacklist](actions/delete-blacklist.md) | delete | Deletes an existing blacklist from Magileads. |
| [Get Blacklist](actions/get-blacklist.md) | read | Retrieves a blacklist profile from Magileads. |
| [List Blacklists](actions/list-blacklists.md) | read | Retrieves all available blacklists from Magileads. |
| [Update Blacklist](actions/update-blacklist.md) | update | Updates an existing blacklist in Magileads. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact In List](actions/create-contact-in-list.md) | create | Imports a contact into a Magileads contact list. |
| [Delete Contact In List](actions/delete-contact-in-list.md) | delete | Deletes a contact from a Magileads contact list. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact profile from a Magileads contact list. |
| [List Contact List Contacts](actions/list-contact-list-contacts.md) | read | Retrieves contacts from a Magileads contact list. |
| [Search Contact List Contacts](actions/search-contact-list-contacts.md) | read | Finds contacts in a Magileads contact list by criteria. |
| [Update Contact In List](actions/update-contact-in-list.md) | update | Updates a contact in a Magileads contact list. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in Magileads. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from Magileads. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list profile from Magileads. |
| [List Contact List Names](actions/list-contact-list-names.md) | read | Retrieves contact list IDs and names from Magileads. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves all contact lists from Magileads. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in Magileads. |

### Prm Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get PRM Contact](actions/get-prm-contact.md) | read | Retrieves a PRM contact profile from Magileads. |
| [List PRM Contacts](actions/list-prm-contacts.md) | read | Retrieves your PRM contacts from Magileads. |

### Prm Custom Status

| Action | Operation | Description |
| --- | --- | --- |
| [Create PRM Custom Status](actions/create-prm-custom-status.md) | create | Creates a new PRM custom status in Magileads. |
| [Delete PRM Custom Status](actions/delete-prm-custom-status.md) | delete | Deletes a custom PRM status from Magileads. |
| [List PRM Custom Statuses](actions/list-prm-custom-statuses.md) | read | Retrieves PRM custom statuses from Magileads. |
| [Update PRM Custom Status](actions/update-prm-custom-status.md) | update | Updates an existing PRM custom status in Magileads. |

### Prm Nurturing

| Action | Operation | Description |
| --- | --- | --- |
| [Create PRM Nurturing](actions/create-prm-nurturing.md) | create | Creates a new PRM nurturing in Magileads. |
| [Delete PRM Nurturing](actions/delete-prm-nurturing.md) | delete | Deletes an existing PRM nurturing from Magileads. |
| [Get PRM Nurturing](actions/get-prm-nurturing.md) | read | Retrieves a PRM nurturing from Magileads. |
| [List PRM Nurturings](actions/list-prm-nurturings.md) | read | Retrieves your PRM nurturings from Magileads. |
| [Update PRM Nurturing](actions/update-prm-nurturing.md) | update | Updates an existing PRM nurturing in Magileads. |

### Prm Status

| Action | Operation | Description |
| --- | --- | --- |
| [List PRM Statuses](actions/list-prm-statuses.md) | read | Retrieves your PRM statuses from Magileads. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Magileads. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Magileads. |
| [List Tags](actions/list-tags.md) | read | Retrieves all available tags from Magileads. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Magileads. |

