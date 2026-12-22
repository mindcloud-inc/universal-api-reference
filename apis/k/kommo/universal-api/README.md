# <img src="https://images.mindcloud.co/apps/icons/kommo_1773246605470.png" alt="Kommo logo" width="28" height="28"> Kommo: Universal API

Manage leads, contacts, pipelines, and sales tasks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kommo/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 137
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kommo.com
- **Vendor API docs:** https://developers.kommo.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kommo/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (137)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read |  |
| [Stop Bot](actions/stop-bot.md) | update |  |

### Bot Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Bot](actions/run-bot.md) | create |  |
| [Run Bots](actions/run-bots.md) | create |  |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create |  |

### Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Catalogs](actions/bulk-update-catalogs.md) | update |  |
| [Create Catalog](actions/create-catalog.md) | create |  |
| [Get Catalog](actions/get-catalog.md) | read |  |
| [List Catalogs](actions/list-catalogs.md) | read |  |
| [Update Catalog](actions/update-catalog.md) | update |  |

### Catalog Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Catalog Custom Fields](actions/bulk-update-catalog-custom-fields.md) | update |  |
| [Create Catalog Custom Field](actions/create-catalog-custom-field.md) | create |  |
| [Get Catalog Custom Field](actions/get-catalog-custom-field.md) | read |  |
| [List Catalog Custom Fields](actions/list-catalog-custom-fields.md) | read |  |
| [Update Catalog Custom Field](actions/update-catalog-custom-field.md) | update |  |

### Catalog Element

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Catalog Elements](actions/bulk-update-catalog-elements.md) | update |  |
| [Create Catalog Element](actions/create-catalog-element.md) | create |  |
| [Get Catalog Element](actions/get-catalog-element.md) | read |  |
| [List Catalog Elements](actions/list-catalog-elements.md) | read |  |
| [Update Catalog Element](actions/update-catalog-element.md) | update |  |

### Chat Template

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Chat Templates](actions/bulk-update-chat-templates.md) | update |  |
| [Create Chat Template](actions/create-chat-template.md) | create |  |
| [Delete Chat Template](actions/delete-chat-template.md) | delete |  |
| [Delete Chat Templates](actions/delete-chat-templates.md) | delete |  |
| [Get Chat Template](actions/get-chat-template.md) | read |  |
| [List Chat Templates](actions/list-chat-templates.md) | read |  |

### Chat Template Review

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Chat Template For Review](actions/submit-chat-template-for-review.md) | update |  |
| [Update Chat Template Review](actions/update-chat-template-review.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Companies](actions/bulk-update-companies.md) | update |  |
| [Create Company](actions/create-company.md) | create |  |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Contacts](actions/bulk-update-contacts.md) | update |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Chat](actions/create-contact-chat.md) | create |  |
| [List Contact Chats](actions/list-contact-chats.md) | read |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Custom Fields](actions/bulk-update-custom-fields.md) | update |  |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [Delete Custom Field](actions/delete-custom-field.md) | delete |  |
| [Get Custom Field](actions/get-custom-field.md) | read |  |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |
| [Update Custom Field](actions/update-custom-field.md) | update |  |

### Custom Field Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field Group](actions/create-custom-field-group.md) | create |  |
| [Delete Custom Field Group](actions/delete-custom-field-group.md) | delete |  |
| [Get Custom Field Group](actions/get-custom-field-group.md) | read |  |
| [List Custom Field Groups](actions/list-custom-field-groups.md) | read |  |
| [Update Custom Field Group](actions/update-custom-field-group.md) | update |  |

### Entity Link

| Action | Operation | Description |
| --- | --- | --- |
| [Link Entity](actions/link-entity.md) | create |  |
| [List Entity Links](actions/list-entity-links.md) | read |  |
| [Unlink Entity](actions/unlink-entity.md) | delete |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Types](actions/list-event-types.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Entity File](actions/attach-entity-file.md) | create |  |
| [Detach Entity File](actions/detach-entity-file.md) | delete |  |
| [List Entity Files](actions/list-entity-files.md) | read |  |

### File Link

| Action | Operation | Description |
| --- | --- | --- |
| [List File Links](actions/list-file-links.md) | read |  |

### Incoming Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Incoming Lead](actions/accept-incoming-lead.md) | update |  |
| [Create Incoming Call Lead](actions/create-incoming-call-lead.md) | create |  |
| [Create Incoming Form Lead](actions/create-incoming-form-lead.md) | create |  |
| [Decline Incoming Lead](actions/decline-incoming-lead.md) | delete |  |
| [Get Incoming Lead](actions/get-incoming-lead.md) | read |  |
| [Link Incoming Lead](actions/link-incoming-lead.md) | update |  |
| [List Incoming Leads](actions/list-incoming-leads.md) | read |  |

### Incoming Lead Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Incoming Leads Summary](actions/get-incoming-leads-summary.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Leads](actions/bulk-update-leads.md) | update |  |
| [Create Complex Lead](actions/create-complex-lead.md) | create |  |
| [Create Lead](actions/create-lead.md) | create |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Update Lead](actions/update-lead.md) | update |  |

### Loss Reason

| Action | Operation | Description |
| --- | --- | --- |
| [Get Loss Reason](actions/get-loss-reason.md) | read |  |
| [List Loss Reasons](actions/list-loss-reasons.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Notes](actions/bulk-update-notes.md) | update |  |
| [Create Note](actions/create-note.md) | create |  |
| [Get Note](actions/get-note.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |
| [List Notes For Entity](actions/list-notes-for-entity.md) | read |  |
| [Pin Note](actions/pin-note.md) | update |  |
| [Unpin Note](actions/unpin-note.md) | update |  |
| [Update Note](actions/update-note.md) | update |  |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline](actions/create-pipeline.md) | create |  |
| [Delete Pipeline](actions/delete-pipeline.md) | delete |  |
| [Get Pipeline](actions/get-pipeline.md) | read |  |
| [List Pipelines](actions/list-pipelines.md) | read |  |
| [Update Pipeline](actions/update-pipeline.md) | update |  |

### Pipeline Stage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline Stage](actions/create-pipeline-stage.md) | create |  |
| [Delete Pipeline Stage](actions/delete-pipeline-stage.md) | delete |  |
| [Get Pipeline Stage](actions/get-pipeline-stage.md) | read |  |
| [List Pipeline Stages](actions/list-pipeline-stages.md) | read |  |
| [Update Pipeline Stage](actions/update-pipeline-stage.md) | update |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create |  |
| [Delete Role](actions/delete-role.md) | delete |  |
| [Get Role](actions/get-role.md) | read |  |
| [List Roles](actions/list-roles.md) | read |  |
| [Update Role](actions/update-role.md) | update |  |

### Salesbot Run

| Action | Operation | Description |
| --- | --- | --- |
| [Continue Salesbot](actions/continue-salesbot.md) | update |  |
| [Run Salesbot](actions/run-salesbot.md) | create |  |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Sources](actions/bulk-update-sources.md) | update |  |
| [Create Source](actions/create-source.md) | create |  |
| [Delete Source](actions/delete-source.md) | delete |  |
| [Delete Sources](actions/delete-sources.md) | delete |  |
| [Get Source](actions/get-source.md) | read |  |
| [List Sources](actions/list-sources.md) | read |  |
| [Update Source](actions/update-source.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Entity Tags](actions/bulk-update-entity-tags.md) | update |  |
| [Create Tag](actions/create-tag.md) | create |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Entity Tags](actions/update-entity-tags.md) | update |  |

### Talk

| Action | Operation | Description |
| --- | --- | --- |
| [Close Talk](actions/close-talk.md) | update |  |
| [Get Talk](actions/get-talk.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Tasks](actions/bulk-update-tasks.md) | update |  |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhooks](actions/delete-webhooks.md) | delete |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Website Button

| Action | Operation | Description |
| --- | --- | --- |
| [Create Website Button](actions/create-website-button.md) | create |  |
| [Get Website Button](actions/get-website-button.md) | read |  |
| [List Website Buttons](actions/list-website-buttons.md) | read |  |
| [Update Website Button](actions/update-website-button.md) | update |  |

### Website Button Online Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Website Button Online Chat](actions/create-website-button-online-chat.md) | create |  |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Widget](actions/delete-widget.md) | delete |  |
| [Get Widget](actions/get-widget.md) | read |  |
| [Install Widget](actions/install-widget.md) | create |  |
| [List Widgets](actions/list-widgets.md) | read |  |

