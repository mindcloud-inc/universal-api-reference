# <img src="https://images.mindcloud.co/apps/icons/sign-well_1773341791294.png" alt="SignWell logo" width="28" height="28"> SignWell: Universal API

Send, sign, and manage documents and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signWell/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.signwell.com
- **Vendor API docs:** https://developers.signwell.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credentials](actions/get-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signWell/actions/get-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Bulk Send

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Send](actions/create-bulk-send.md) | create | Creates a new bulk send in SignWell. |
| [Get Bulk Send](actions/get-bulk-send.md) | read | Retrieves details for a bulk send in SignWell. |
| [Get Bulk Send CSV Template](actions/get-bulk-send-csv-template.md) | read | Retrieves a bulk send CSV template from SignWell. |
| [Get Bulk Send Documents](actions/get-bulk-send-documents.md) | read | Retrieves documents for a bulk send in SignWell. |
| [List Bulk Sendings](actions/list-bulk-sendings.md) | read | Lists bulk sends available in SignWell. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Completed PDF](actions/completed-pdf.md) | read | Retrieves a completed document PDF from SignWell. |
| [Create Document](actions/create-document.md) | create | Creates a new document in SignWell. |
| [Create Document from Template](actions/create-document-from-template.md) | create | Creates a new document from a template in SignWell. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from SignWell. |
| [Get Document](actions/get-document.md) | read | Retrieves document details and recipients from SignWell. |
| [Send Reminder](actions/send-reminder.md) | create | Sends a reminder for an unsigned document in SignWell. |
| [Update and Send Document](actions/update-and-send-document.md) | update | Updates and sends a draft document in SignWell. |
| [Update Recipients](actions/update-recipients.md) | update | Updates recipients on a sent document in SignWell. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credentials](actions/get-credentials.md) | read | Retrieves account and user details from SignWell. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in SignWell. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from SignWell. |
| [Get Template](actions/get-template.md) | read | Retrieves template details and fields from SignWell. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in SignWell. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook subscription in SignWell. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook subscription from SignWell. |
| [List Webhooks](actions/list-webhooks.md) | read | Lists webhook subscriptions configured in SignWell. |

