# <img src="https://images.mindcloud.co/apps/icons/resend-icon-black_1770823594778.png" alt="Resend logo" width="28" height="28"> Resend: Universal API

The best way to reach humans instead of spam folders.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/resend/latest
- **Category:** Communication / Email Communications
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://resend.com
- **Vendor API docs:** https://resend.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List API Keys](actions/list-api-keys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resend/actions/list-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Resend. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an existing API key from Resend. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from Resend. |

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Audience](actions/delete-audience.md) | delete | Deletes an existing audience from Resend. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Broadcasts](actions/list-broadcasts.md) | read | Retrieves broadcasts from Resend. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Resend. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Resend. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Resend. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Resend. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Resend. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a new domain in Resend. |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing domain from Resend. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Resend. |
| [Retrieve Domain](actions/retrieve-domain.md) | read | Retrieves a domain from Resend. |
| [Update Domain](actions/update-domain.md) | update | Updates an existing domain in Resend. |
| [Verify Domain](actions/verify-domain.md) | update | Triggers verification for an existing domain in Resend. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Email](actions/cancel-email.md) | update | Cancels a scheduled email in Resend. |
| [List Received Emails](actions/list-received-emails.md) | read | Retrieves received emails from Resend. |
| [List Sent Emails](actions/list-sent-emails.md) | read | Retrieves sent emails from Resend. |
| [Retrieve Email](actions/retrieve-email.md) | read | Retrieves an email from Resend. |
| [Send Batch Emails](actions/send-batch-emails.md) | create | Sends up to 100 emails in a Resend batch. |
| [Send Email](actions/send-email.md) | create | Creates a new email in Resend. |
| [Update Email](actions/update-email.md) | update | Updates an existing email in Resend. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Audience](actions/create-audience.md) | create | Creates a new audience in Resend. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from Resend. |
| [Retrieve Audience](actions/retrieve-audience.md) | read | Retrieves an audience from Resend. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Resend. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Resend. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Resend. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Resend. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Resend. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Resend. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Resend. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Resend. |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read | Retrieves a webhook from Resend. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Resend. |

