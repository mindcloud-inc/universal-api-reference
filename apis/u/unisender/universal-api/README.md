# <img src="https://images.mindcloud.co/apps/icons/unisender-icon-180_1775673512434.png" alt="Unisender logo" width="28" height="28"> Unisender: Universal API

Unisender is an email, SMS, contact-list, and subscriber management platform for bulk messaging, subscriber data, templates, campaigns, and delivery statistics through the Unisender API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unisender/latest
- **Category:** Marketing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.unisender.com/
- **Vendor API docs:** https://www.unisender.com/ru/support/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unisender/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Common Stats](actions/get-campaign-common-stats.md) | read | Retrieves campaign summary stats from Unisender. |
| [Get Campaign Delivery Stats](actions/get-campaign-delivery-stats.md) | read | Retrieves campaign delivery stats from Unisender. |
| [Get Campaign Status](actions/get-campaign-status.md) | read | Retrieves a campaign status from Unisender. |
| [Get Campaigns](actions/get-campaigns.md) | read | Retrieves campaigns from Unisender. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Field Values](actions/get-contact-field-values.md) | read | Retrieves contact field values from Unisender. |
| [Get Fields](actions/get-fields.md) | read | Retrieves custom fields from Unisender. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sender Domain List](actions/get-sender-domain-list.md) | read | Retrieves sender domain details from Unisender. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Unisender. |
| [Get Templates](actions/get-templates.md) | read | Retrieves templates from Unisender. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Unisender. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Check Email](actions/check-email.md) | read | Retrieves email validation results from Unisender. |

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Export Contacts](actions/export-contacts.md) | read | Exports contacts from Unisender as an asynchronous job. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Unisender. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from Unisender. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Unisender. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Unisender. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Check SMS](actions/check-sms.md) | read | Retrieves SMS validation results from Unisender. |
| [Get Actual Message Version](actions/get-actual-message-version.md) | read | Retrieves the current message version from Unisender. |
| [Get Message](actions/get-message.md) | read | Retrieves a message from Unisender. |
| [Get Messages](actions/get-messages.md) | read | Retrieves messages from Unisender. |
| [Get Web Version](actions/get-web-version.md) | read | Retrieves a message web version from Unisender. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from Unisender. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber Note](actions/get-subscriber-note.md) | read | Retrieves a subscriber note from Unisender. |
| [Get Subscriber Notes](actions/get-subscriber-notes.md) | read | Retrieves subscriber notes from Unisender. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Visited Links](actions/get-visited-links.md) | read | Retrieves visited links from Unisender. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Unisender. |
| [Get Contact Count](actions/get-contact-count.md) | read | Retrieves a filtered contact count from Unisender. |
| [Get Total Contacts Count](actions/get-total-contacts-count.md) | read | Retrieves the total contact count from Unisender. |
| [Is Contact In Lists](actions/is-contact-in-lists.md) | read | Finds whether a contact is in Unisender lists. |
| [Subscribe Contact](actions/subscribe-contact.md) | create | Creates a subscribed contact in Unisender. |
| [Unsubscribe Contact](actions/unsubscribe-contact.md) | update | Updates a contact subscription in Unisender. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tags](actions/get-tags.md) | read | Retrieves tags from Unisender. |

