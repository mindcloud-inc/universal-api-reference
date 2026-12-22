# <img src="https://images.mindcloud.co/apps/icons/images_1773776373065.jpeg" alt="Sakari SMS logo" width="28" height="28"> Sakari SMS: Universal API

Send SMS campaigns and manage contacts, forms, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sakariSMS/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sakari.io
- **Vendor API docs:** https://developer.sakari.io/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create And Execute Campaign](actions/create-and-execute-campaign.md) | create | Creates and launches a campaign in Sakari SMS. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Sakari SMS. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Sakari SMS. |
| [Get Campaign by ID](actions/get-campaign-by-id.md) | read | Retrieves a campaign from Sakari SMS. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves account campaigns from Sakari SMS. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Sakari SMS. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Sakari SMS. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Sakari SMS. |
| [Get Contact by ID](actions/get-contact-by-id.md) | read | Retrieves a contact from Sakari SMS. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves account contacts from Sakari SMS. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Sakari SMS. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Close Conversation](actions/close-conversation.md) | update | Closes a conversation in Sakari SMS. |
| [Get Conversation by ID](actions/get-conversation-by-id.md) | read | Retrieves a conversation from Sakari SMS. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves account conversations from Sakari SMS. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead Form Conversion Data](actions/get-lead-form-conversion-data.md) | read | Retrieves lead form conversion data from Sakari SMS. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Existing Form](actions/activate-existing-form.md) | update | Activates an existing lead form in Sakari SMS. |
| [Create Lead Form](actions/create-lead-form.md) | create | Creates a new lead form in Sakari SMS. |
| [Deactivate Existing Form](actions/deactivate-existing-form.md) | update | Deactivates an existing lead form in Sakari SMS. |
| [Delete Lead Form](actions/delete-lead-form.md) | delete | Deletes an existing lead form from Sakari SMS. |
| [Get Lead Form](actions/get-lead-form.md) | read | Retrieves a lead form from Sakari SMS. |
| [List Lead Forms](actions/list-lead-forms.md) | read | Retrieves lead forms from Sakari SMS. |
| [Update Lead Form](actions/update-lead-form.md) | update | Updates an existing lead form in Sakari SMS. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves account messages from Sakari SMS. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message by ID](actions/get-message-by-id.md) | read | Retrieves a message from Sakari SMS. |
| [Send Messages](actions/send-messages.md) | create | Sends text messages through Sakari SMS. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Sakari SMS. |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves an account balance from Sakari SMS. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Phone Numbers](actions/list-available-phone-numbers.md) | read | Finds available phone numbers in Sakari SMS. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead Form Analytic Data](actions/get-lead-form-analytic-data.md) | read | Retrieves lead form analytics from Sakari SMS. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Sakari SMS. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Sakari SMS. |
| [Get Template by ID](actions/get-template-by-id.md) | read | Retrieves a template from Sakari SMS. |
| [List Lead Form Templates](actions/list-lead-form-templates.md) | read | Retrieves lead form templates from Sakari SMS. |
| [List Templates](actions/list-templates.md) | read | Retrieves account templates from Sakari SMS. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Sakari SMS. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link by ID](actions/get-link-by-id.md) | read | Retrieves a link from Sakari SMS. |
| [List Link Sources](actions/list-link-sources.md) | read | Retrieves link sources from Sakari SMS. |
| [List Links](actions/list-links.md) | read | Retrieves account links from Sakari SMS. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Webhooks](actions/list-active-webhooks.md) | read | Retrieves active webhooks from Sakari SMS. |
| [Subscribe To Message Events](actions/subscribe-to-message-events.md) | create | Subscribes to message events in Sakari SMS. |

