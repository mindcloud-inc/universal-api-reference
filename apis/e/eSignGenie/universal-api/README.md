# <img src="https://images.mindcloud.co/apps/icons/e-sign-genie_1774900274148.png" alt="eSign Genie logo" width="28" height="28"> eSign Genie: Universal API

Manage Foxit eSign envelopes, templates, webhooks, reports, and user administration from the Foxit eSign API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eSignGenie/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.foxit.com/api/esign-api/
- **Vendor API docs:** https://docs.developer-api.foxit.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Download Single Document PDF](actions/download-single-document-pdf.md) | read | Retrieves a document PDF from eSign Genie. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Download Report](actions/download-report.md) | read | Retrieves an envelope report from eSign Genie. |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Envelope](actions/cancel-envelope.md) | update | Cancels an envelope in eSign Genie. |
| [Create Envelope from Template](actions/create-envelope-from-template.md) | create | Creates a new envelope from a template in eSign Genie. |
| [Create Envelope from URL](actions/create-envelope-from-url.md) | create | Creates a new envelope from document URLs in eSign Genie. |
| [Delete Envelopes](actions/delete-envelopes.md) | delete | Deletes envelopes from eSign Genie. |
| [Download Envelope Files](actions/download-envelope-files.md) | read | Retrieves envelope files from eSign Genie. |
| [Get Envelope Activity History](actions/get-envelope-activity-history.md) | read | Retrieves envelope activity history from eSign Genie. |
| [Get Envelope Details](actions/get-envelope-details.md) | read | Retrieves envelope details from eSign Genie. |
| [Get Envelope Ids](actions/get-envelope-ids.md) | read | Retrieves envelope IDs from eSign Genie. |
| [Modify Shared Envelope](actions/modify-shared-envelope.md) | update | Updates a shared envelope in eSign Genie. |
| [Move Envelopes to Recycle Bin](actions/move-envelopes-to-recycle-bin.md) | delete | Moves envelopes to the recycle bin in eSign Genie. |
| [Send Draft Envelope](actions/send-draft-envelope.md) | update | Sends a draft envelope in eSign Genie. |
| [Send Signature Reminder](actions/send-signature-reminder.md) | update | Sends a signature reminder from eSign Genie. |
| [Update Envelope Fields](actions/update-envelope-fields.md) | update | Updates envelope fields in eSign Genie. |
| [Update Envelope Recipients](actions/update-envelope-recipients.md) | update | Updates envelope recipients in eSign Genie. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template from URL](actions/create-template-from-url.md) | create | Creates a new template from document URLs in eSign Genie. |
| [Get a List of All Templates](actions/get-a-list-of-all-templates.md) | read | Retrieves templates from eSign Genie. |
| [Get Template Details](actions/get-template-details.md) | read | Retrieves template details from eSign Genie. |
| [Get Templates by Template IDs](actions/get-templates-by-template-i-ds.md) | read | Retrieves templates from eSign Genie by template ID. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in eSign Genie. |
| [List All Users](actions/list-users.md) | read | Retrieves users from eSign Genie. |
| [Update User](actions/update-user.md) | update | Updates an existing user in eSign Genie. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Channel](actions/create-webhook-channel.md) | create | Creates a new webhook channel in eSign Genie. |
| [Deactivate Webhook Channel](actions/deactivate-webhook-channel.md) | update | Deactivates a webhook channel in eSign Genie. |
| [Delete Webhook Channel](actions/delete-webhook-channel.md) | delete | Deletes a webhook channel from eSign Genie. |
| [Get Webhook Channel Details](actions/get-webhook-channel-details.md) | read | Retrieves webhook channel details from eSign Genie. |
| [List All Webhook Channels](actions/list-all-webhook-channels.md) | read | Retrieves webhook channels from eSign Genie. |
| [Reactivate Webhook Channel](actions/reactivate-webhook-channel.md) | update | Reactivates a webhook channel in eSign Genie. |
| [Update Webhook Channel](actions/update-webhook-channel.md) | update | Updates an existing webhook channel in eSign Genie. |

