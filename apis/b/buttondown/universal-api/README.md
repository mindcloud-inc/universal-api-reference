# <img src="https://images.mindcloud.co/apps/icons/buttondown_1773944518839.png" alt="Buttondown logo" width="28" height="28"> Buttondown: Universal API

Manage Buttondown newsletters, subscribers, emails, automations, and webhooks through the official Buttondown API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/buttondown/latest
- **Category:** Communication / Email Communications
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://buttondown.com
- **Vendor API docs:** https://docs.buttondown.com/api-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Newsletters](actions/list-newsletters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/list-newsletters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Create Draft Email](actions/create-draft-email.md) | create | Creates a draft email in Buttondown. |
| [Delete Email](actions/delete-email.md) | delete | Deletes an existing email from Buttondown. |
| [List Emails](actions/list-emails.md) | read | Retrieves emails from Buttondown. |
| [Retrieve Email](actions/retrieve-email.md) | read | Retrieves an email from Buttondown. |
| [Send Draft Email](actions/send-draft-email.md) | create | Sends a draft email from Buttondown to specific recipients. |
| [Update Draft Email](actions/update-draft-email.md) | update | Updates an existing draft email in Buttondown. |

### Newsletter

| Action | Operation | Description |
| --- | --- | --- |
| [List Newsletters](actions/list-newsletters.md) | read | Retrieves newsletters from Buttondown. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Buttondown. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from Buttondown. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from Buttondown. |
| [Retrieve Subscriber](actions/retrieve-subscriber.md) | read | Retrieves a subscriber from Buttondown by ID or email address. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Buttondown. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Buttondown. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Buttondown. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Buttondown. |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read | Retrieves a webhook from Buttondown. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Buttondown. |

### Webhook Attempt

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Attempts](actions/list-webhook-attempts.md) | read | Retrieves webhook attempts from Buttondown. |
| [Test Webhook](actions/test-webhook.md) | create | Sends a test event to a Buttondown webhook. |

