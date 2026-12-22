# <img src="https://images.mindcloud.co/apps/icons/flexmail_1774459322048.png" alt="Flexmail logo" width="28" height="28"> Flexmail: Universal API

Manage contacts, opt-ins, imports, and webhooks in Flexmail

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flexmail/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flexmail.be
- **Vendor API docs:** https://api.flexmail.eu/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Flexmail. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact record from Flexmail. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from your Flexmail account. |
| [Replace Contact](actions/replace-contact.md) | update | Replaces an existing contact in Flexmail. |
| [Unsubscribe Contact](actions/unsubscribe-contact.md) | update | Unsubscribes an existing contact from Flexmail communications. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Flexmail. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves available custom fields from Flexmail. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves available contact sources from Flexmail. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Opt-In](actions/submit-opt-in.md) | create | Creates an opt-in form submission in Flexmail. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Opt-In Forms](actions/list-opt-in-forms.md) | read | Retrieves opt-in forms from your Flexmail account. |

### Import Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Import Records](actions/add-contact-import-records.md) | update | Adds records to a contact import in Flexmail. |
| [Create Contact Import](actions/create-contact-import.md) | create | Creates a new contact import in Flexmail. |
| [Get Contact Import](actions/get-contact-import.md) | read | Retrieves a contact import from Flexmail. |
| [Start Contact Import](actions/start-contact-import.md) | update | Starts a contact import in Flexmail. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves available contact segments from Flexmail. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Interest Subscription](actions/create-interest-subscription.md) | create | Creates an interest subscription for a contact in Flexmail. |
| [Delete Interest Subscription](actions/delete-interest-subscription.md) | delete | Deletes an interest subscription from a contact in Flexmail. |
| [List Contact Interest Subscriptions](actions/list-contact-interest-subscriptions.md) | read | Retrieves interest subscriptions for a contact from Flexmail. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Interests](actions/list-interests.md) | read | Retrieves available contact interests from Flexmail. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Flexmail. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook endpoint from Flexmail. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook endpoint from Flexmail. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhook endpoints from Flexmail. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Flexmail. |

