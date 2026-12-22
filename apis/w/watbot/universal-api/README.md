# <img src="https://images.mindcloud.co/apps/icons/watbot_1776458995892.png" alt="Watbot logo" width="28" height="28"> Watbot: Universal API

Build chatbots, manage contacts, and automate customer messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/watbot/latest
- **Category:** Communication / Team Messaging
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://watbot.ru
- **Vendor API docs:** https://docs.watbot.ru

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/watbot/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves current account details from Watbot. |

### Broadcast Message

| Action | Operation | Description |
| --- | --- | --- |
| [Queue Broadcast Message](actions/queue-broadcast-message.md) | create | Queues a broadcast message in Watbot. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Contact](actions/create-or-update-contact.md) | create | Finds a contact in Watbot, or creates one if no match is found. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Watbot. |
| [Set Ysell Status](actions/set-ysell-status.md) | update | Updates a contact's Ysell status in Watbot. |

### Contact Account

| Action | Operation | Description |
| --- | --- | --- |
| [Add Funds To Contact Account](actions/add-funds-to-contact-account.md) | update | Adds funds to a contact account in Watbot. |
| [Create Contact Account](actions/create-contact-account.md) | create | Creates a new contact account in Watbot. |
| [Delete Contact Account](actions/delete-contact-account.md) | delete | Deletes an existing contact account from Watbot. |
| [List Contact Accounts](actions/list-contact-accounts.md) | read | Retrieves contact accounts from Watbot. |
| [Withdraw Funds From Contact Account](actions/withdraw-funds-from-contact-account.md) | update | Withdraws funds from a contact account in Watbot. |

### Contact Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact Variable](actions/delete-contact-variable.md) | delete | Deletes a contact variable from Watbot. |
| [List Contact Variables](actions/list-contact-variables.md) | read | Retrieves contact variables from Watbot. |
| [Set Contact Variable](actions/set-contact-variable.md) | update | Sets a contact variable in Watbot. |

### List Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add List Item](actions/add-list-item.md) | create | Creates a new list item in Watbot. |
| [Delete List Item](actions/delete-list-item.md) | delete | Deletes an existing list item from Watbot. |
| [List List Items](actions/list-list-items.md) | read | Retrieves list items from a Watbot list schema. |
| [Update List Item](actions/update-list-item.md) | update | Updates an existing list item in Watbot. |

### List Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Create List Schema](actions/create-list-schema.md) | create | Creates a new list schema in Watbot. |
| [Delete List Schema](actions/delete-list-schema.md) | delete | Deletes an existing list schema from Watbot. |
| [Get List Schema](actions/get-list-schema.md) | read | Retrieves a list schema from Watbot. |
| [List List Schemas](actions/list-list-schemas.md) | read | Retrieves list schemas from Watbot. |

### List Schema Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add List Schema Field](actions/add-list-schema-field.md) | update | Adds a field to a list schema in Watbot. |
| [Delete List Schema Field](actions/delete-list-schema-field.md) | delete | Deletes a list schema field from Watbot. |

### Media File

| Action | Operation | Description |
| --- | --- | --- |
| [Decode Media Short Link](actions/decode-media-short-link.md) | read | Decodes a media short link in Watbot. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message By External ID](actions/send-message-by-external-id.md) | create | Creates a new message in Watbot by external contact ID. |
| [Send Message To Contact](actions/send-message-to-contact.md) | create | Creates a new message for a Watbot contact. |

### Referral

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Referrals](actions/list-contact-referrals.md) | read | Retrieves referrals for a Watbot contact. |

### Referral Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Referral Network](actions/count-referral-network.md) | read | Retrieves referral network counts for a Watbot contact. |

### Referrer

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Referrers](actions/list-contact-referrers.md) | read | Retrieves referrers for a Watbot contact. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Tag To Contact](actions/attach-tag-to-contact.md) | update | Attaches a tag to a contact in Watbot. |
| [Detach Tag From Contact](actions/detach-tag-from-contact.md) | delete | Detaches a tag from a contact in Watbot. |
| [List Bot Tags](actions/list-bot-tags.md) | read | Retrieves bot tags from Watbot. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves contact tags from Watbot. |

### Whatsapp Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message To WhatsApp](actions/send-message-to-whats-app.md) | create | Creates a new WhatsApp message in Watbot. |

