# <img src="https://images.mindcloud.co/apps/icons/viesus-favicon_1774978032743.png" alt="Viesus logo" width="28" height="28"> Viesus: Universal API

Viesus Cloud GraphQL API for image and PDF enhancement workflows, uploads, folders, webhooks, workflows, and credit usage.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/viesus/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 43
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.viesus.com
- **Vendor API docs:** https://docs.viesus.cloud

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viesus/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (43)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves the current account in Viesus. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Viesus. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an API key from Viesus. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from your Viesus account. |
| [Refresh API Key](actions/refresh-api-key.md) | update | Refreshes an API key in Viesus. |

### Api Key Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key Usage](actions/get-api-key-usage.md) | read | Retrieves API key usage from Viesus. |

### Api Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read | Retrieves the current Viesus API version. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Credits](actions/get-remaining-credits.md) | read | Retrieves the remaining credits in Viesus. |

### Enhanced Image

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Enhancement](actions/cancel-enhancement.md) | update | Cancels an image enhancement in Viesus. |
| [Create Enhanced Image](actions/create-enhanced-image.md) | create | Creates an enhanced image in Viesus. |
| [Get Completed Enhanced Image](actions/get-completed-enhanced-image.md) | read | Retrieves a completed enhanced image from Viesus. |
| [Get Enhanced Image](actions/get-enhanced-image.md) | read | Retrieves an enhanced image from Viesus. |
| [Upsert Enhanced Image Feedback](actions/upsert-enhanced-image-feedback.md) | update | Creates or updates enhanced image feedback in Viesus. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze PDF](actions/analyze-pdf.md) | update | Analyzes a PDF upload in Viesus. |
| [Complete Signed Upload](actions/complete-signed-upload.md) | update | Completes a signed upload in Viesus. |
| [Create Signed Upload URL](actions/create-signed-upload-url.md) | create | Creates a signed upload URL in Viesus. |
| [Create Upload From URL](actions/create-upload-from-url.md) | create | Creates an upload in Viesus from a URL. |
| [Delete Uploads](actions/delete-uploads.md) | delete | Deletes uploaded files from your Viesus account. |
| [Get Upload](actions/get-upload.md) | read | Retrieves an upload record from Viesus. |
| [List Uploads](actions/list-uploads.md) | read | Retrieves uploads from your Viesus account. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Viesus. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Viesus. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder record from Viesus. |
| [Get Folder Breadcrumb](actions/get-folder-breadcrumb.md) | read | Retrieves a folder breadcrumb from Viesus. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from your Viesus account. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Viesus. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from your Viesus account. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from your Viesus account. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves available subscription plans from Viesus. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Viesus account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Viesus. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Viesus. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Viesus. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook endpoint from Viesus. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook endpoints from your Viesus account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Viesus. |

### Webhook Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Logs](actions/list-webhook-logs.md) | read | Retrieves webhook delivery logs from Viesus. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Viesus. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes an existing workflow from Viesus. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow record from Viesus. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from your Viesus account. |
| [Update Workflow Settings](actions/update-workflow-settings.md) | update | Updates workflow settings in your Viesus account. |
| [Update Workflow Triggers](actions/update-workflow-triggers.md) | update | Updates workflow triggers in your Viesus account. |

