# <img src="https://images.mindcloud.co/apps/icons/idq-qv2pih-t-logos_1775059663672.jpeg" alt="AvoSMS logo" width="28" height="28"> AvoSMS: Universal API

Send SMS campaigns and manage contacts, templates, and responses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/avoSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.avosms.com/en
- **Vendor API docs:** https://www.avosms.com/en/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoSMS/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves your account balance from AvoSMS. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in AvoSMS. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from AvoSMS. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in AvoSMS. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact List](actions/create-contact-list.md) | create | Creates a new contact list in AvoSMS. |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes an existing contact list from AvoSMS. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list and its contacts from AvoSMS. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from AvoSMS. |
| [Rename Contact List](actions/rename-contact-list.md) | update | Updates an existing contact list in AvoSMS. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Destinations](actions/list-available-destinations.md) | read | Retrieves available destinations from AvoSMS. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender](actions/create-sender.md) | create | Creates a new sender in AvoSMS. |
| [Delete Sender](actions/delete-sender.md) | delete | Deletes an existing sender from AvoSMS. |
| [List Senders](actions/list-senders.md) | read | Retrieves senders from AvoSMS. |

### Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS with AvoSMS. |

### Sms Response

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS Responses](actions/list-sms-responses.md) | read | Retrieves SMS responses from AvoSMS. |

### Sms Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Template](actions/create-sms-template.md) | create | Creates a new SMS template in AvoSMS. |
| [Delete SMS Template](actions/delete-sms-template.md) | delete | Deletes an existing SMS template from AvoSMS. |
| [Get SMS Template](actions/get-sms-template.md) | read | Retrieves an SMS template from AvoSMS. |
| [List SMS Templates](actions/list-sms-templates.md) | read | Retrieves SMS templates from AvoSMS. |
| [Update SMS Template](actions/update-sms-template.md) | update | Updates an existing SMS template in AvoSMS. |

