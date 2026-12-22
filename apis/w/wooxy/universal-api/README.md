# <img src="https://images.mindcloud.co/apps/icons/wooxy_1775665270084.png" alt="Wooxy logo" width="28" height="28"> Wooxy: Universal API

Create, launch, and analyze multichannel marketing campaigns with AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wooxy/latest
- **Category:** Marketing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wooxy.com
- **Vendor API docs:** https://wooxy.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Statistics](actions/get-message-statistics.md) | read | Retrieves email message statistics from Wooxy. |
| [Send Batch Email](actions/send-batch-email.md) | create | Sends a batch email through Wooxy. |
| [Send Batch Triggered Email](actions/send-batch-triggered-email.md) | create | Sends batch triggered emails through Wooxy. |
| [Send Email](actions/send-email.md) | create | Sends an email through your Wooxy account. |
| [Send Triggered Email](actions/send-triggered-email.md) | create | Sends a triggered email through Wooxy. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves your current Wooxy account information. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Variable](actions/create-account-variable.md) | create | Creates a new account variable in Wooxy. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Wooxy. |
| [Create Contact List Variable](actions/create-contact-list-variable.md) | create | Creates a new contact list variable in Wooxy. |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Wooxy. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Wooxy. |
| [Delete Account Variable](actions/delete-account-variable.md) | delete | Deletes an existing account variable from Wooxy. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Wooxy. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Wooxy. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Wooxy. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from your Wooxy account. |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from Wooxy. |
| [Get Contact Mutation Request Status](actions/get-contact-mutation-request-status.md) | read | Retrieves contact mutation request statuses from Wooxy. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from your Wooxy account. |
| [List Account Variables](actions/list-account-variables.md) | read | Retrieves account variables from your Wooxy account. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Finds contact lists in your Wooxy account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Wooxy account. |
| [Update Account Variable](actions/update-account-variable.md) | update | Updates an existing account variable in Wooxy. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Wooxy. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Wooxy. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Wooxy. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Wooxy. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from your Wooxy account. |
| [List Templates](actions/list-templates.md) | read | Finds templates in your Wooxy account. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Wooxy. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a new domain in Wooxy. |
| [Create Event](actions/create-event.md) | create | Creates a new event in Wooxy. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing domain from Wooxy. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Wooxy. |
| [Fire Event](actions/fire-event.md) | create | Fires a custom event in Wooxy. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from your Wooxy account. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from your Wooxy account. |
| [List Domains](actions/list-domains.md) | read | Finds domains in your Wooxy account. |
| [List Events](actions/list-events.md) | read | Finds events in your Wooxy account. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Wooxy. |
| [Verify Domain](actions/verify-domain.md) | update | Verifies an existing domain in Wooxy. |

