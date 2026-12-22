# <img src="https://images.mindcloud.co/apps/icons/uni-one_1774973620451.png" alt="UniOne logo" width="28" height="28"> UniOne: Universal API

Send emails, manage domains and projects, and track delivery

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uniOne/latest
- **Category:** Marketing
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://unione.io/
- **Vendor API docs:** https://docs.unione.io/en/web-api-ref

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get System Info](actions/get-system-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-system-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Domain](actions/delete-domain.md) | delete | Deletes an existing domain from UniOne. |
| [Get Domain DNS Records](actions/get-domain-dns-records.md) | read | Retrieves domain DNS records from UniOne. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from UniOne, optionally by exact domain. |
| [Validate DKIM](actions/validate-dkim.md) | read | Validates DKIM records for a domain in UniOne. |
| [Validate Domain Verification Record](actions/validate-domain-verification-record.md) | read | Validates a domain verification record in UniOne. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Sends an email message through UniOne. |
| [Subscribe Email](actions/subscribe-email.md) | create | Subscribes an email address through UniOne. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Single Email](actions/validate-single-email.md) | read | Validates a single email address in UniOne. |

### Event Dump Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Dump Job](actions/create-event-dump-job.md) | create | Creates an event dump job in UniOne. |
| [Delete Event Dump Job](actions/delete-event-dump-job.md) | delete | Deletes an event dump job from UniOne. |
| [Get Event Dump Job](actions/get-event-dump-job.md) | read | Retrieves an event dump job from UniOne. |
| [List Event Dump Jobs](actions/list-event-dump-jobs.md) | read | Retrieves event dump jobs from UniOne. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in UniOne. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from UniOne. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from UniOne, optionally by project ID. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in UniOne. |

### Suppression

| Action | Operation | Description |
| --- | --- | --- |
| [Add Suppression](actions/add-suppression.md) | create | Adds an email address to UniOne's suppression list. |
| [Delete Suppression](actions/delete-suppression.md) | delete | Deletes a suppression from UniOne by email address. |
| [Get Suppression](actions/get-suppression.md) | read | Retrieves suppression details from UniOne by email address. |
| [List Suppressions](actions/list-suppressions.md) | read | Retrieves suppressions from UniOne with optional filters. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Info](actions/get-system-info.md) | read | Retrieves account and usage details from UniOne. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from UniOne. |
| [List Tags](actions/list-tags.md) | read | Retrieves all saved tags from UniOne. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Template](actions/create-or-update-template.md) | create | Creates or updates an email template in UniOne. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an email template from UniOne by ID. |
| [Get Template](actions/get-template.md) | read | Retrieves an email template from UniOne by ID. |
| [List Templates](actions/list-templates.md) | read | Retrieves email templates from UniOne, optionally by name. |

### Unsubscribed Email

| Action | Operation | Description |
| --- | --- | --- |
| [Check Unsubscribed](actions/check-unsubscribed.md) | read | Checks whether an email address is unsubscribed in UniOne. |
| [List Unsubscribed](actions/list-unsubscribed.md) | read | Retrieves unsubscribed email addresses from UniOne. |
| [Set Unsubscribed](actions/set-unsubscribed.md) | create | Adds an email address to UniOne's unsubscribed list. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Webhook](actions/create-or-update-webhook.md) | create | Creates or updates a webhook in UniOne. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from UniOne by URL. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from UniOne by URL. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhooks from UniOne for the account. |

