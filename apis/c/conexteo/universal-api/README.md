# <img src="https://images.mindcloud.co/apps/icons/logo-ligne-1600x340-orange_1781642048949.png" alt="Conexteo logo" width="28" height="28"> Conexteo: Universal API

Conexteo: Send SMS and RCS campaigns, manage contacts, track replies

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/conexteo/latest
- **Category:** Marketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://conexteo.com
- **Vendor API docs:** https://developers.conexteo.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contact Lists](actions/list-contact-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conexteo/actions/list-contact-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts](actions/add-contacts.md) | create | Creates contacts in Conexteo. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Conexteo. |
| [List Contacts In Contact List](actions/list-contacts-in-contact-list.md) | read | Finds contacts in a Conexteo contact list. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Conexteo. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a contact list in Conexteo. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from Conexteo. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from Conexteo. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Finds contact lists in Conexteo. |
| [Update Contact List](actions/update-contact-list.md) | update | Updates an existing contact list in Conexteo. |

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves account credits from Conexteo. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Message History](actions/list-message-history.md) | read | Finds message history in Conexteo. |
| [Send Dynamic SMS](actions/send-dynamic-sms.md) | create | Creates a dynamic SMS message in Conexteo. |
| [Send Manual SMS](actions/send-manual-sms.md) | create | Creates a manual SMS message in Conexteo. |
| [Send SMS To Contact Lists](actions/send-sms-to-contact-lists.md) | create | Creates an SMS message for Conexteo contact lists. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a message template in Conexteo. |
| [Get Model](actions/get-model.md) | read | Retrieves a message template from Conexteo. |
| [List Models](actions/list-models.md) | read | Finds message templates in Conexteo. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manual Stop](actions/create-manual-stop.md) | create | Creates a manual stop in Conexteo. |
| [List All Message Replies](actions/list-all-message-replies.md) | read | Finds all message replies in Conexteo. |
| [List Message Replies](actions/list-message-replies.md) | read | Finds message replies in Conexteo. |
| [List RCS Models](actions/list-rcs-models.md) | read | Finds RCS templates in Conexteo. |

### Stop

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Stop](actions/delete-stop.md) | delete | Deletes an existing stop from Conexteo. |
| [List Stops](actions/list-stops.md) | read | Finds stopped subscribers in Conexteo. |

