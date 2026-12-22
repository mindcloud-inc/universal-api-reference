# <img src="https://images.mindcloud.co/apps/icons/eztexting-logo_1773343203836.jpeg" alt="EZ Texting logo" width="28" height="28"> EZ Texting: Universal API

SMS marketing and messaging for contacts, groups, conversations, media, reports, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eZTexting/latest
- **Category:** Support / Contact Center
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eztexting.com/
- **Vendor API docs:** https://developers.eztexting.com/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credit Balance](actions/get-credit-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts to Contact Group](actions/add-contacts-to-contact-group.md) | update | Adds contacts to a contact group in EZ Texting. |
| [Create Contact Group](actions/create-contact-group.md) | create | Creates a contact group in EZ Texting. |
| [Create Media File](actions/create-media-file.md) | create | Creates a media file in EZ Texting. |
| [Create Message](actions/create-message.md) | create | Creates a message in EZ Texting. |
| [Create or Update a Batch of Contacts](actions/create-or-update-a-batch-of-contacts.md) | update | Creates or updates multiple contacts in EZ Texting. |
| [Create or Update Contact](actions/create-or-update-contact.md) | update | Creates or updates a contact in EZ Texting. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in EZ Texting. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from EZ Texting. |
| [Delete Contact Group](actions/delete-contact-group.md) | delete | Deletes a contact group from EZ Texting. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from EZ Texting. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from EZ Texting by phone number. |
| [Get Contact Group](actions/get-contact-group.md) | read | Retrieves a contact group from EZ Texting. |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves account credit balance from EZ Texting. |
| [Get Media File](actions/get-media-file.md) | read | Retrieves a media file from EZ Texting. |
| [List Contact Groups](actions/list-contact-groups.md) | read | Retrieves contact groups from EZ Texting. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from EZ Texting. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from EZ Texting. |
| [List Media Files](actions/list-media-files.md) | read | Retrieves media files from EZ Texting. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from EZ Texting. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from EZ Texting. |
| [Remove Contacts from Contact Group](actions/remove-contacts-from-contact-group.md) | update | Removes contacts from a contact group in EZ Texting. |
| [Update Contact Group](actions/update-contact-group.md) | update | Updates a contact group in EZ Texting. |

