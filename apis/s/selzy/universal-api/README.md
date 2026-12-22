# <img src="https://images.mindcloud.co/apps/icons/selzy_1774990143453.png" alt="Selzy logo" width="28" height="28"> Selzy: Universal API

Create campaigns, manage contacts, and track email performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/selzy/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://selzy.com
- **Vendor API docs:** https://selzy.com/en/support/api/common/bulk-email/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contact Lists](actions/list-contact-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/list-contact-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Campaign](actions/cancel-campaign.md) | update | Cancels a scheduled campaign in Selzy. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Selzy. |
| [Get Campaign Common Stats](actions/get-campaign-common-stats.md) | read | Retrieves common campaign stats from Selzy. |
| [Get Campaign Delivery Stats](actions/get-campaign-delivery-stats.md) | read | Retrieves campaign delivery stats from Selzy. |
| [Get Campaign Status](actions/get-campaign-status.md) | read | Retrieves the status of a Selzy campaign. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Selzy. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Exclude Contact](actions/exclude-contact.md) | update | Excludes a contact from one or more Selzy lists. |
| [Export Contacts](actions/export-contacts.md) | read | Exports contacts from Selzy. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Selzy. |
| [Get Contact Count](actions/get-contact-count.md) | read | Retrieves the contact count for a Selzy list. |
| [Get Total Contact Count](actions/get-total-contact-count.md) | read | Retrieves the total contact count for a Selzy user. |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into Selzy. |
| [Subscribe Contact](actions/subscribe-contact.md) | create | Subscribes a contact to one or more Selzy lists. |
| [Unsubscribe Contact](actions/unsubscribe-contact.md) | update | Marks a contact as unsubscribed in Selzy. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Field](actions/create-contact-field.md) | create | Creates a new contact field in Selzy. |
| [List Contact Fields](actions/list-contact-fields.md) | read | Retrieves contact fields from Selzy. |
| [Update Contact Field](actions/update-contact-field.md) | update | Updates an existing contact field in Selzy. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Check Email](actions/check-email.md) | read | Retrieves the delivery status of a Selzy email. |
| [Send Email](actions/send-email.md) | create | Sends a single email through Selzy. |
| [Send Test Email](actions/send-test-email.md) | create | Sends a test email from a Selzy message. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in Selzy. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from Selzy. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Selzy. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in Selzy. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Message](actions/create-email-message.md) | create | Creates a new email message in Selzy. |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from Selzy. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Selzy. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from Selzy. |
| [Update Email Message](actions/update-email-message.md) | update | Updates an existing email message in Selzy. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Selzy. |

