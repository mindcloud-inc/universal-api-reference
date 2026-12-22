# <img src="https://images.mindcloud.co/apps/icons/smoove_1773772468976.png" alt="Smoove logo" width="28" height="28"> Smoove: Universal API

Manage contacts, lists, campaigns, and landing page leads

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smoove/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smoove.io
- **Vendor API docs:** https://rest.smoove.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Active Contacts](actions/list-active-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smoove/actions/list-active-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new email campaign in Smoove. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing email campaign from Smoove. |
| [Get Campaign Statistics](actions/get-campaign-statistics.md) | read | Retrieves aggregated statistics for a Smoove email campaign. |
| [Send Campaign](actions/send-campaign.md) | update | Sends a saved email campaign in Smoove. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Check Contact Exists](actions/check-contact-exists.md) | read | Checks whether a contact exists in Smoove. |
| [Create Or Update Contact](actions/create-or-update-contact.md) | create | Creates a new contact in Smoove, or updates an existing one. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Smoove by identifier. |
| [Import Contacts in Bulk](actions/import-contacts-in-bulk.md) | create | Imports contacts into Smoove in bulk. |
| [List Active Contacts](actions/list-active-contacts.md) | read | Retrieves active contacts from Smoove. |
| [List Blacklisted Contacts](actions/list-blacklisted-contacts.md) | read | Retrieves blacklisted contacts from Smoove. |
| [List Unsubscribed Contacts](actions/list-unsubscribed-contacts.md) | read | Retrieves unsubscribed contacts from Smoove. |
| [Resubscribe Contact](actions/resubscribe-contact.md) | update | Resubscribes a contact to Smoove campaigns and lists. |
| [Unsubscribe Contact](actions/unsubscribe-contact.md) | update | Unsubscribes a contact from Smoove campaigns and lists. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Smoove by identifier. |

### Contact Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Fields](actions/list-contact-fields.md) | read | Retrieves contact field definitions from Smoove. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Recipients](actions/list-campaign-recipients.md) | read | Retrieves recipient responses for a Smoove email campaign. |
| [List Contacts In List](actions/list-contacts-in-list.md) | read | Retrieves contacts from a specific Smoove list. |
| [List Landing Page Recipients](actions/list-landing-page-recipients.md) | read | Retrieves subscribers for a Smoove landing page. |

### Landing Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Landing Page](actions/get-landing-page.md) | read | Retrieves a landing page from Smoove. |
| [List Landing Pages](actions/list-landing-pages.md) | read | Retrieves landing pages from Smoove. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new contact list in Smoove. |
| [Get List](actions/get-list.md) | read | Retrieves a contact list from Smoove. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Smoove. |

