# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1774906234237.png" alt="SMASHSEND Email Marketing logo" width="28" height="28"> SMASHSEND Email Marketing: Universal API

Create campaigns, automate journeys, send emails, and manage contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMASHSENDEmailMarketing/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smashsend.com/
- **Vendor API docs:** https://smashsend.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read | Validates a SMASHSEND API key and returns its details. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Contact](actions/create-or-update-contact.md) | create | Creates or updates a contact in SMASHSEND by email. |
| [Delete Contact By Email](actions/delete-contact-by-email.md) | delete | Deletes a contact from SMASHSEND by email address. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact by ID from SMASHSEND. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your SMASHSEND workspace. |
| [Search Contacts](actions/search-contacts.md) | read | Finds a contact in SMASHSEND by email address. |

### Contact Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Property](actions/create-contact-property.md) | create | Creates a new contact property in SMASHSEND. |
| [Delete Contact Property](actions/delete-contact-property.md) | delete | Deletes a contact property from SMASHSEND. |
| [Get Contact Property](actions/get-contact-property.md) | read | Retrieves a contact property by ID from SMASHSEND. |
| [List Contact Properties](actions/list-contact-properties.md) | read | Retrieves contact properties from your SMASHSEND workspace. |
| [Update Contact Property](actions/update-contact-property.md) | update | Updates an existing contact property in SMASHSEND. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track Event](actions/track-event.md) | create | Tracks a single contact event in SMASHSEND. |
| [Track Events Batch](actions/track-events-batch.md) | create | Tracks multiple contact events in SMASHSEND in one batch. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in SMASHSEND. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from SMASHSEND. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook by ID from SMASHSEND. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your SMASHSEND workspace. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in SMASHSEND. |

