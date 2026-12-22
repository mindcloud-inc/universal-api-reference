# <img src="https://images.mindcloud.co/apps/icons/apple-icon_1774979024045.png" alt="Presenton logo" width="28" height="28"> Presenton: Universal API

Presenton is an AI presentation generation platform and API for creating, exporting, editing, and managing presentations, templates, images, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/presenton/latest
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://presenton.ai
- **Vendor API docs:** https://docs.presenton.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Presentation](actions/export-presentation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presenton/actions/export-presentation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (37)

### Async Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Presentation From JSON Async](actions/create-presentation-from-json-async.md) | create |  |
| [Create Presentation From JSON Async V3](actions/create-presentation-from-json-async-v3.md) | create |  |
| [Generate Presentation Async](actions/generate-presentation-async.md) | create |  |
| [Generate Presentation Async V3](actions/generate-presentation-async-v3.md) | create |  |
| [Get Async Presentation Generation Status](actions/get-async-presentation-generation-status.md) | read |  |
| [Get Async Task Status V3](actions/get-async-task-status-v3.md) | read |  |

### Credit Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Info](actions/get-credit-info.md) | read |  |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Uploaded Images](actions/list-uploaded-images.md) | read |  |
| [List Uploaded Images V3](actions/list-uploaded-images-v3.md) | read |  |

### Presentation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Presentation From JSON](actions/create-presentation-from-json.md) | create |  |
| [Create Presentation From JSON V3](actions/create-presentation-from-json-v3.md) | create |  |
| [Delete Presentation](actions/delete-presentation.md) | delete |  |
| [Derive Presentation](actions/derive-presentation.md) | create |  |
| [Edit Presentation](actions/edit-presentation.md) | update |  |
| [Generate Presentation](actions/generate-presentation.md) | create |  |
| [Generate Presentation V3](actions/generate-presentation-v3.md) | create |  |
| [Get Presentation](actions/get-presentation.md) | read |  |
| [Get Presentation Editor View](actions/get-presentation-editor-view.md) | read |  |
| [List Presentations](actions/list-presentations.md) | read |  |
| [List Presentations V3](actions/list-presentations-v3.md) | read |  |
| [List Presentations V3 Editor View](actions/list-presentations-v3-editor-view.md) | read |  |

### Presentation Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Presentation](actions/export-presentation.md) | read |  |
| [Export Presentation V3](actions/export-presentation-v3.md) | read |  |

### Presentation Outline

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Presentation Outlines V3](actions/generate-presentation-outlines-v3.md) | create |  |

### Smart Design

| Action | Operation | Description |
| --- | --- | --- |
| [List Smart Designs](actions/list-smart-designs.md) | read |  |

### Standard Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Standard Template](actions/get-standard-template.md) | read |  |
| [Get Standard Template Example](actions/get-standard-template-example.md) | read |  |
| [List Standard Templates](actions/list-standard-templates.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [Get Template Example](actions/get-template-example.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Subscriptions V3](actions/list-webhook-subscriptions-v3.md) | read |  |
| [Subscribe to Webhook](actions/subscribe-to-webhook.md) | create |  |
| [Subscribe to Webhook V3](actions/subscribe-to-webhook-v3.md) | create |  |
| [Unsubscribe All Webhook Subscriptions V3](actions/unsubscribe-all-webhook-subscriptions-v3.md) | delete |  |
| [Unsubscribe from Webhook](actions/unsubscribe-from-webhook.md) | delete |  |
| [Unsubscribe from Webhook V3](actions/unsubscribe-from-webhook-v3.md) | delete |  |

